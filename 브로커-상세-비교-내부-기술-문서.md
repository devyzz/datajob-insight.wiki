# ✅ Kafka vs RabbitMQ 장단점 비교

항목 | Kafka + Spark 💥 | RabbitMQ 🐇
-- | -- | --
목표 | ✅초고속 스트리밍 처리 + 실시간 분석 | ✅순서 보장 + 복잡한 워크플로우 제어
사용 예시 | ✅- 채용 크롤링 데이터 실시간 수집/정제- Spark로 ML, 통계 분석- 실시간 대시보드 / 알림 트리거 | ✅- 크롤링 → 정제 → 저장 순차 처리- PDF 요약 → 알림 → Slack 전송 등 직렬 흐름
속도 | ✅ 초당 수만 건 이상 처리 가능✅ 적재적소 분산 소비 가능 | ⚠️ 큐가 밀리면 지연⚠️ 병렬 처리 제한적
장애 복구 | ✅ offset 기반 복구 / 중복 방지✅ 컨슈머 다운 시 재처리 가능 | ✅ 메시지 ack 기반 보존 가능✅ queue durable 설정 필요
확장성 | ✅ 파티션/컨슈머 수평 확장 무제한✅ 고가용성 설계에 용이 | ✅ 여러 큐/worker로 분산 가능⚠️ 큐간 의존성 주의
Python 연동성 | ✅ kafka-python, confluent-kafka+ Spark Streaming API | ✅ pika, kombu, Celery[rabbitmq]
Docker / Airflow 연동 | ✅ Kafka + Spark 클러스터✅ Airflow DAG으로 관리 가능 | ✅ docker 쉬움✅ Celery + Rabbit + Airflow 연계 쉬움
실시간성 | ✅ 실시간 이벤트 처리에 탁월✅ 시간 민감 서비스에 적합 | ⚠️ 순차 처리로 밀릴 수 있음⚠️ 대용량 처리엔 부적합
유지보수성 | ⚠️복잡하지만 구축 후 자동화로 안정적Kafka Connect, Schema Registry 등 지원 도구 많음 | ✅ 설정 단순하지만 큐 설계 중요Queue 간 트러블슈팅 주의
유지보수 편의성 | ⚠️ 복잡함: ➤ Kafka 운영/모니터링 어렵고 ➤ Spark 클러스터 관리 필요 | ✅ 쉬움: ➤ Celery 로그, retry, 모니터링(flower 등) 쉽게 구축 ➤ RabbitMQ UI로 큐 상태 실시간 확인
Airflow 연계 가능성 | ✅ DAG으로 Kafka 소비 + Spark 작업 연계 가능➤ ML pipeline 자동화 탁월 | ✅ Celery Task를 Airflow로 감쌈➤ DAG 노드로 워커 task 연결 쉬움
배치 처리 적합성 | ✅ Streaming 처리 + 배치 결합 가능➤ Spark Batch도 사용 가능 | ✅ 주로 배치나 비동기 처리에 적합➤ 시간 예약, 큐 기반 자동화에 유리
오류 처리 및 복구 전략 | ✅ offset 기반 재처리, checkpoint➤ 다소 설정 복잡 | ✅ 메시지 유실 방지(ack), retry, dead-letter 큐 등 쉬운 구성
모니터링/관찰 가능성 | ⚠️ 별도 도구 필요 (Kafka UI, Spark UI, Prometheus 등 연동 필요) | ✅ 쉬움: Celery Flower + RabbitMQ UI ➤ 상태 시각화/실시간 확인 쉬움
적합한 상황 | - 데이터가 많고 실시간 분석이 핵심- ETL + ML + 추천까지 확장- 로그 기반 이벤트 파이프라인 중심 | - 단계별 Task가 명확할 때- 정제/요약/Slack 전송 등 순차 처리가 중요할 때

 ---

# 📌 설계 철학 및 구조 차이 요약

- **Kafka**는 `분산 로그 기반 스트리밍 플랫폼`으로,
  - 메시지를 **디스크 로그에 저장**하고, 컨슈머가 직접 가져가 처리하는 **Pull 구조**
  - **프로듀서와 컨슈머가 시간·공간적으로 완전히 분리(decoupled)**됨
  - 동일한 메시지를 여러 컨슈머가 동시에 병렬 소비할 수 있어 **수평 확장 및 재처리에 유리**

- **RabbitMQ**는 `전통적인 메시지 브로커`로,
  - 브로커가 컨슈머에게 메시지를 **Push**하는 구조
  - **ACK 기반 순차 처리**에 강하며, 복잡한 라우팅 로직 (Exchange, Routing key 등) 설정이 용이
  - 메시지는 기본적으로 한 번 소비되면 큐에서 삭제되어 **재처리에 불리함**

> Kafka는 "컨슈머가 똑똑한 구조 (Smart Consumer)",  
> RabbitMQ는 "브로커가 똑똑한 구조 (Smart Broker)"에 가깝습니다.

---
