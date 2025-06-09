# 1. 메시지 브로커 선택 (Kafka vs RabbitMQ)
저희 _Job았죠?_ 팀에서는 채용 공고 데이터를 안정적으로 수집하고 분석하기 위해 크롤러와 후속 처리 단계 사이에 메시지 브로커(큐)가 반드시 필요하다고 판단했습니다.

초기 후보로는 Kafka, RabbitMQ, Redis Stream 등을 고려하였으며,

최종 후보 Kafka와 RabbitMQ를 비교 분석한 끝에 Kafka를 메시지 브로커로 채택하였습니다. 

두 기술은 처리 방식과 철학부터 큰 차이가 있으며, 간략한 요약은 다음과 같습니다:

| 항목             | Kafka                                         | RabbitMQ                                |
|------------------|----------------------------------------------|------------------------------------------|
| 메시지 모델      | 분산 로그 기반, Pub/Sub 스트리밍            | 전통적인 큐 기반 메시지 브로커           |
| 처리 방식        | Consumer가 직접 pull, 오프셋 관리            | Broker가 push, 처리 후 메시지 삭제       |
| 리플레이 지원    | ✅ (오프셋 기반 재처리 가능)                 | ❌ (1회 처리 후 메시지 삭제)             |
| 확장성           | ✅ 파티셔닝 구조로 수평 확장 용이             | ❌ 큐별 복제 구조로 확장 시 오버헤드 발생 |
| 철학 요약        | 느슨한 결합 + 높은 처리량 + 유연한 구조      | 즉시처리 + 복잡한 라우팅에 강점          |

> 👉 [[[내부 문서] 브로커 상세 비교(Kafka vs RabbitMQ)]]

# 2. 채용 공고 파이프라인 구조(크롤링단계)
Kafka 선정 이유를 설명하기에 앞서, 

현재 우리팀이 크롤링 단계에서 설계한 채용 공고 데이터 파이프라인의 전체 흐름은 아래와 같습니다.

<img src="https://github.com/user-attachments/assets/c57d0682-085a-4db7-ac64-54e817ce4df4" width="90%">

🔧 구성 요약
- **Airflow 신규 크롤러**: 각 채용 플랫폼에서 신규 채용 URL 주기 수집
- **상세 크롤러 Consumer**: 상세 정보를 크롤링
- **Kafka**: 이벤트 중심 연결 (job-url-new → job-details-fetched 등)
- **Kafka Connect**: MongoDB or S3에 원문 저장
- **PostgreSQL**: 정제 데이터 저장
- **Spark**: Airflow가 트리거하는 배치 분석 담당

> 👉 [[[내부 문서] 채용 공고 크롤링 상세 동작]]


# 3. Kafka 선정 이유
처음엔 Airflow 하나의 DAG에서 크롤링한 데이터를 바로 MongoDB or S3에 저장하는 구조를 설계했습니다.  
하지만 이 구조는 단순한 만큼 다음과 같은 한계가 있었습니다:

## ❌ 기존 구조의 한계점

### 1. **높은 결합도 (Tight Coupling)**
   - Airflow 크롤러와 MongoDB 저장 로직이 직접 연결되어 있음
   - 크롤러 변경 시 저장 로직까지 수정 필요 → 유지보수성 낮음

### 2. **단일 장애점 (Single Point of Failure)**
   - 크롤러 또는 DB 어느 한 쪽에서 문제가 발생하면 전체 파이프라인 중단  
   - 장애 격리가 불가능한 구조

### 3. **후속 처리 흐름이 제한됨**  
   - 다른 기능을 추가하려면 기존 Airflow DAG나 DB 스키마를 손대야 함  
   - 추천 시스템, 태깅기, 알림 시스템, 워드클라우드 처리기 등 다양한 소비자(Consumer)를 붙이기 어려움


## ✅ Kafka를 선택한 이유
Kafka는 단순 메시지 브로커가 아니라 “시스템 간의 경계 역할을 수행하는 이벤트 스트리밍 플랫폼”입니다.  
Kafka의 도입은 다음과 같은 설계 철학과 실무 구조적 장점을 고려한 결정입니다.

### 1. **시간적 / 공간적 decoupling 구현**
Kafka는 공식 design 문서에서 다음과 같은 철학을 강조합니다:
> **“A modern distributed system must be decoupled in both space and time.”**  
> → 시스템 구성요소는 동시에 작동하지 않아도 되며, 서로를 몰라도 연결될 수 있어야 한다. 
> — Apache Kafka 4. Design 원칙
- Kafka에서는 Producer는 메시지를 보내기만 하고,
- Consumer는 언제든지 자신이 필요한 시점에서 메시지를 읽음
- 서로가 동시에 실행 중일 필요도, 서로의 존재를 인지할 필요도 없음

→ 이 구조에서는 Airflow로 동작하는 크롤러는 신규 채용 공고 URL만 보내고 빠지고,

→ 상세 크롤러나 저장기, 분석기는 Kafka를 통해 **느슨하게 연결된 상태로 독립적 동작**

→ 신규 채용 공고 URL을 가져오는 작업은 상세 채용 정보 크롤링보다 훨씬 더 가볍고 단순

***

### 2. **모듈 분리 + 병렬 확장 구조 확보**
Kafka 토픽 기반 구조를 활용하면,
- 동일한 메시지를 여러 Consumer가 구독 가능
- 즉, 한 번 수집된 데이터로 **다양한 처리 흐름을 병렬로 확장 가능**
예시:
- `job-details-fetched` 토픽에 아래 Consumer를 붙일 수 있음
  - MongoDB 저장기
  - PostgreSQL 정제기
  - OCR 파서
  - 추천 모델용 feature 생성기(옵션)

→ 신규 기능이 생겨도 기존 구성에 영향 없이 **자유롭게 붙였다 떼는 구조 완성**

***
### 3. **장애 격리 및 유연한 복구 (Replay)**
Kafka는 메시지를 토픽 로그에 **지속적으로 저장**하기 때문에
- 소비자가 장애로 멈췄다가도 복구 시 **이전 오프셋부터 다시 읽을 수 있음**
- 메시지를 한 번만 전달하는 것이 아니라, **필요할 때 다시 소비할 수 있는 구조**
→ 예를 들어 MongoDB 저장기나 Spark 집계기가 실패해도,
Kafka에 저장된 메시지를 다시 읽어 복구 가능  

→ **데이터 손실 없이 안정적 운영 가능**

***
### 4. **향후 실시간 처리 시스템으로의 확장 용이**
현재는 Airflow + 배치 기반 구조지만,
- 추후 프론트를 붙여 사용자 이벤트 (검색, 클릭 등)를 Kafka로 전송하고
- Spark Structured Streaming 또는 Flink와 연계하여
- 실시간 트렌드 분석, 추천 시스템, 사용자 알림 등으로 확장 가능

→ 지금의 구조는 **미래 실시간 시스템으로의 전환 기반을 내포**

***
### 5. **분산 처리 / 확장성 중심의 아키텍처 확립**
Kafka는 
- 메시지를 여러 **파티션**으로 분산 저장하고
- 컨슈머 그룹이 파티션을 나눠 병렬로 처리하므로

→ 대용량 데이터를 병렬로 처리해도 병목 없이 확장 가능  

→ 팀원이 많아져도 각자가 담당하는 컴포넌트를 컨슈머 단위로 분리 개발 가능

---

참고로, Kafka 공식 문서에서는 Kafka를  
"통합된 실시간 데이터 피드 처리 플랫폼"이라고 정의하며,  

- 시간 및 공간적 디커플링  
- 높은 처리량  
- 내장된 파티셔닝 / 복제 / 내고장성  

등을 핵심 설계 철학으로 강조하고 있습니다.

우리 팀 역시 Kafka의 이러한 구조적 강점을 파이프라인에 적용함으로써,  
**데이터 수집부터 저장, 처리, 분석까지의 전 과정을 보다 견고하고 유연한 구조로 개선**할 수 있을거라 예상합니다.

### ✅요약
| 항목                        | Kafka 도입 기대 효과                                |
|-----------------------------|-----------------------------------------------------|
| 시스템 결합도               | ✅ 낮춤 → 각 컴포넌트 독립 운용                    |
| 장애 복구 / 탄력성         | ✅ 메시지 재처리(replay), 소비자 장애 복구 용이    |
| 신규 기능 추가 확장성      | ✅ 토픽만 구독하면 병렬 확장 가능                  |
| 실시간 처리 전환 가능성    | ✅ 웹 프론트 이벤트 → 실시간 분석 구조 전환 가능   |
| 파이프라인 유연성           | ✅ 구성 변경 없이도 재사용 가능                    |


### 📚 참고 링크 (References)
- 🔗 [Kafka 공식 문서: Kafka Design](https://kafka.apache.org/documentation/#design)
- 🔗 [Apache Kafka 소개 (Intro)](https://kafka.apache.org/intro)
- 🔗 [Confluent Docs – Kafka Architecture 설명](https://docs.confluent.io/platform/current/kafka/kafka-architecture.html)
- 🔗 [Confluent Blog – Kafka vs RabbitMQ 비교](https://www.confluent.io/blog/kafka-fastest-messaging-system/)
- 🔗 [AWS Blog – Kafka vs RabbitMQ 선택 가이드](https://aws.amazon.com/ko/blogs/big-data/kafka-vs-rabbitmq-choosing-the-right-messaging-system/)
- 🔗 [Redpanda – Kafka의 Pub/Sub 아키텍처 설명](https://redpanda.com/blog/apache-kafka-architecture-explained)
- 🔗 [Apache Spark Docs – Kafka Structured Streaming 연동](https://spark.apache.org/docs/latest/structured-streaming-kafka-integration.html)
- 🔗 [arXiv 논문 – Kafka: a Distributed Messaging System for Log Processing](https://arxiv.org/abs/1909.07429)
- 🔗 [Instaclustr – Kafka 기반 스트리밍 아키텍처 사례](https://www.instaclustr.com/blog/apache-kafka-architecture/)



