## ❓왜 Docker를 도입해야할까?

우리 프로젝트는 기능 단위로 분리된 MSA 구조로 구성되어 있다. 개발자가 각 서비스별로 병렬 개발을 진행해야 하는 상황에서 환경 통일은 필수적이다. 서비스마다 사용하는 언어나 라이브러리, 실행 조건이 다르고, Kafka나 Spark, Redis처럼 외부 시스템도 많기에 모든 구성 요소를 컨테이너화해 동일한 조건에서 실행할 수 있어야 한다.

Docker는 이를 해결하는 가장 실용적인 방법이다. 각 서비스는 Dockerfile로 이미지화하고, docker-compose로 통합 실행 환경을 구성함으로써 개발 환경의 일관성과 재현성을 확보할 수 있다. 또한, Docker 기반 구성은 이후 Kubernetes 배포 및 CI/CD 자동화에도 자연스럽게 연결된다.

즉, 다시 정리하자면 아래와 같다.

### 1. **서비스 단위로 독립된 실행 환경 구성**
   - Python, Spark, FastAPI 등 서로 다른 환경을 각각 격리된 컨테이너로 운영할 수 있다.

### 2. **모든 팀원이 동일한 로컬 개발 환경 사용 가능**
   - Dockerfile과 `docker-compose.yml`을 통해 복잡한 종속성 없이 개발 시작 가능하다.

### 3. **Kubernetes 배포와의 자연스러운 연결**
   - 각 마이크로서비스는 Docker 이미지로 패키징되어 Kubernetes에 배포될 수 있다.


---
## ❓ 그렇다면 도커는 무엇일까?

아래와 같은 예를 들어보자! ^ㅅ^<br>
![image](https://github.com/user-attachments/assets/8f52fa07-5e96-434e-a635-7b602686e9f3)<br>
첫 번째는 머신러닝 모델 서빙용 API다.
Flask와 TensorFlow 1.15 기반으로 개발되었고, Python 3.6 환경에서만 안정적으로 작동한다.<Br>
TensorFlow 1.x는 Python 3.7 이상 버전과 호환성 문제가 있어, Python 버전이 조금만 달라도 모델이 정상적으로 로드되지 않거나 실행 오류가 발생한다.

두 번째는 최신 웹 서비스로, FastAPI와 asyncio 기반 기능을 적극 활용하며 개발되었다.<br>
이 앱은 Python 3.11 환경에서 테스트되었고, 최신 언어 기능에 의존하기 때문에 Python 3.9 이하 버전에서는 아예 실행되지 않는다.

이처럼 두 애플리케이션은 서로 다른 Python 버전과 실행 환경을 필요로 한다.<br>
이 두 애플리케이션을 동시에 같은 서버에서 돌려야 한다면 어떻게 해야할까?

전통적으로는 위 문제를 해결하기 위해서는 가상머신(VM)을 사용한다. 
<br>각 서비스마다 OS와 런타임 환경을 갖춘 VM을 생성하고 그 위에 애플리케이션을 실행하는 방식이다. 

![image](https://github.com/user-attachments/assets/78e2ee9f-922d-446c-83a4-73821a693059)

위 그림은 각각 가상화방식을 나타낸다. 
- 호스트 가상화
- 하이퍼바이저 가상화
- 컨테이너 가상화

이 중 도커는 컨테이너 가상화에 해당한다. 컨테이너 가상화는 호스트 OS커널을 공유하되, 파일시스템, 라이브러리, 런타임 등은 완전히 독립적으로 동작한다.
즉, 서로 다른 실행 환경이 필요한 애플리케이션들을 각각 하나의 컨테이너로 분리하고 동일한 서버에 올려 실행함으로써 각 애플리케이션의 독립성과 안정성을 보장할 수 있다.

![image](https://github.com/user-attachments/assets/5039e45a-21ea-4672-bc3e-78d49f0200c2)

---

## ❓ 그럼 컨테이너란 무엇이고 어떻게 만들 수 있는걸까?

컨테이너는 애플리케이션이 실행되기 위한 모든 환경을 하나의 패키지로 묶은 실행 단위다. <br>
코드뿐 아니라 실행에 필요한 라이브러리, 설정 파일, OS 레벨의 의존성까지 포함되며 이 컨테이너는 어디서 실행하든 항상 동일하게 동작한다는 것이 핵심이다.

### 1. Dockerfile 만드는 방법

Docker에서 컨테이너는 이미지로부터 생성된다. 이 때 이미지를 만드는 파일이 바로 `Dockerfile`이다. 

```Dockerfile
#1. 베이스 이미지를 명시해준다.
FROM baseImage

#2. 추가적으로 필요한 파일을 다운받기 위한 명령어를 명시한다.
RUN command

#3. 컨테이너 시작 시 실행 될 명령어를 명시한다. 
CMD ["executable"]
```
우리 프로젝트의 crawler-service 컨테이너를 만든다고 가정한다면 아래와 같다.
```Dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY . /app

RUN pip install -r requirements.txt

CMD ["python", "main.py"]
```
1. `FROM python:3.11-slim`
    - 베이스 이미지 설정
    - `python:3.11-slim` 이미지를 기반으로 새로운 이미지를 만든다.

2. `WORKDIR /app`
    - 작업 디렉토리 설정
    - 이후의 모든 명령(COPY, RUN, CMD 등)은 `/app`디렉토리 안에서 실행되게 된다.

3. `COPY . /app`
    - 현재 로컬 디렉토리의 모든 파일을 컨테이너 `/app`으로 복사한다. 
    - `Dockerfile`이 위치한 경로에 있는 모든 코드, 설정, 의존성 등을 `/app`으로 복사한다.
    - 일반적으로 Python 코드, requirement.txt등이 포함된다. 

4. `RUN pip install -r requirements.txt`
    - 의존성 패키지 설치. 설치 된 라이브러리는 호스트와 무관하게 컨테이너 내부에만 적용된다. 

5. `CMD ["python", "main.py"]`
    - 컨테이너 실행 시 기본으로 실행할 명령어 설정
    - 도커 컨테이너 내부에서 `python main.py` 명령어가 실행되면서 `main.py`스크립트가 실행됨.
    - 호스트 OS에서 `docker run`명령어를 실행하면 해당 명령어가 자동으로 실행된다. 
    - CMD는 하나만 존재할 수 있기 때문에 여러 명령어를 실행해야 한다면 JSON 배열 형식을 권장한다. 

만들어진 도커파일은 아래와 같이 실행된다. 

```bash
1. Dockerfile 작성
2. docker build -t <이미지명> .
3. docker run <이미지명>
```


### Dockerfile의 위치 

```css
datajob-insights/
├── services/
│   ├── crawler-service/
│   │   ├── app/                   # 크롤러 main.py, utils 등
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── k8s/
│   │       ├── deployment.yaml
│   │       └── service.yaml
│   │
│   ├── api-service/
│   │   ├── app/                   # FastAPI app
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── k8s/
│   │       ├── deployment.yaml
│   │       └── service.yaml
│   │
│   ├── consumer-service/
│   │   ├── app/                   # Kafka Consumer
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── k8s/
│   │       ├── deployment.yaml
│   │       └── service.yaml
│
│   ├── etl-service/              # Airflow + Spark ETL 처리용 (배치)
│   └── dashboard-service/        # Streamlit 또는 Superset 등
│
├── infra/
│   ├── docker-compose.yml        # 전체 시스템 통합 구동 파일
│   ├── .env.example              # 환경 변수 예시
│   └── volumes/                  # 데이터 볼륨 바인딩
│
├── .github/
│   └── workflows/
│       └── deploy.yml            # GitHub Actions CI/CD
│
└── README.md
```

### infra/docker-compose.yml

```yaml
version: '3.9'  # Docker Compose 파일 버전

services:
  # ------------------------
  # Kafka 클러스터를 위한 Zookeeper
  # ------------------------
  zookeeper:
    image: bitnami/zookeeper:latest    # Kafka용 Zookeeper 이미지 사용
    ports:
      - "2181:2181"                    # Zookeeper 기본 포트 (Kafka 내부 통신용)

  # ------------------------
  # Kafka 브로커 (중앙 메시지/이벤트 허브)
  # ------------------------
  kafka:
    image: bitnami/kafka:latest        # Kafka 이미지
    ports:
      - "9092:9092"                    # Kafka 기본 외부 노출 포트
    environment:
      KAFKA_CFG_ZOOKEEPER_CONNECT: zookeeper:2181   # Zookeeper와 연결 정보
      KAFKA_CFG_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092  # 컨테이너 간 통신 시 Kafka 주소
    depends_on:
      - zookeeper                      # Zookeeper가 먼저 실행되어야 Kafka 실행 가능

  # ------------------------
  # Redis (실시간 키워드 랭킹 캐시, Streamlit 연동 등)
  # ------------------------
  redis:
    image: redis:latest
    ports:
      - "6379:6379"                    # Redis 기본 포트

  # ------------------------
  # PostgreSQL (분석결과 저장 + Superset 대시보드 연동용)
  # ------------------------
  postgres:
    image: postgres:14
    environment:
      POSTGRES_USER: user             # 초기 사용자명
      POSTGRES_PASSWORD: password     # 초기 비밀번호
      POSTGRES_DB: datajob            # 초기 생성할 DB명
    ports:
      - "5432:5432"                    # PostgreSQL 기본 포트
    volumes:
      - pgdata:/var/lib/postgresql/data  # 데이터 지속 저장을 위한 볼륨 설정

  # ------------------------
  # MongoDB (크롤링 원본 데이터 저장용)
  # ------------------------
  mongo:
    image: mongo:latest
    ports:
      - "27017:27017"                  # MongoDB 기본 포트
    volumes:
      - mongodata:/data/db             # 데이터 볼륨

  # ------------------------
  # 크롤러 서비스 (채용공고 수집 → Kafka Publish)
  # ------------------------
  crawler:
    build: ../services/crawler-service  # Dockerfile 위치
    depends_on:
      - kafka                          # Kafka가 먼저 떠야 크롤링 후 메시지를 보낼 수 있음
    environment:
      KAFKA_BOOTSTRAP_SERVERS: kafka:9092  # Kafka 연결 정보 환경변수

  # ------------------------
  # API 서비스 (FastAPI 기반 사용자 입력 처리 or 결과 제공)
  # ------------------------
  api:
    build: ../services/api-service
    ports:
      - "8000:8000"                    # FastAPI 기본 포트
    depends_on:
      - kafka
      - postgres
    environment:
      KAFKA_BOOTSTRAP_SERVERS: kafka:9092
      POSTGRES_URI: postgres://user:password@postgres:5432/datajob

  # ------------------------
  # Kafka Consumer 서비스 (Kafka → MongoDB 등으로 적재)
  # ------------------------
  consumer:
    build: ../services/consumer-service
    depends_on:
      - kafka
      - mongo
    environment:
      KAFKA_BOOTSTRAP_SERVERS: kafka:9092
      MONGO_URI: mongodb://mongo:27017

  # ------------------------
  # 실시간 대시보드 서비스 (예: Streamlit)
  # ------------------------
  dashboard:
    build: ../services/dashboard-service
    ports:
      - "8501:8501"                    # Streamlit 기본 포트
    depends_on:
      - redis
      - postgres
    environment:
      REDIS_HOST: redis
      POSTGRES_URI: postgres://user:password@postgres:5432/datajob

# ------------------------
# 데이터 저장소 (Docker 볼륨)
# ------------------------
volumes:
  pgdata:     # PostgreSQL 데이터 유지
  mongodata:  # MongoDB 데이터 유지

```

Docker Compose는 여러개의 컨테이너(서비스)를 하나의 설정 파일로 정의하고, 한 번에 실행,종료,관리 할 수 있도록 해주는 도구다.<br>
도커는 기본적으로 `하나의 Dockerfile > 하나의 이미지 > 하나의 컨테이너 실행`이 기본인 구조다.<br>
하지만 우리 프로젝트와 같이 각 도메인 별로 서비스가 분리되어 있고 각 컨테이너를 동시에 띄우고 이들이 서로 연결되어 순서대로 시작되어야 한다면 모든 서비스마다 `docker run <이미지명>`을 명령어로 수행하는 것은 매우 번잡스럽다. <br>
그렇기 때문에 `docker-compose.yml`을 만들어 모든 컨테이너들의 시작과 종료를 한번에 관리하는 것이다.  

```bash
docker compose up -d --build              # 백그라운드 빌드 실행
docker compose logs -f api                # api 서비스 로그 보기
docker compose exec crawler /bin/bash     # crawler 컨테이너 내부 접속
docker compose down --volumes             # 모든 컨테이너 + 볼륨 제거
```

Kubernetes의 활용 방식과 각 Docker 이미지별 배포 전략에 대해서는 추후 별도로 다루도록 하겠습니다!! ^^


--- 

### cf) 프로젝트 흐름도 
```less
[사용자 브라우저]
       │
       ▼
────────────────────────────────────────────────────────────
[services/dashboard-service]
┌──────────────────────────────────────────────────────┐
│ dashboard-service (Streamlit, Superset)              │ :8501
│   ├─ Redis 인기 키워드 → 실시간 랭킹 탭              │
│   ├─ PostgreSQL 채용공고 → 전체 데이터 표, 분석 탭   │
│   └─ (선택) API-service 통해 데이터 fetch            │
└──────────────────────────────────────────────────────┘
         ▲                          ▲
         │                          │
     실시간 캐시                정형 분석 결과
         │                          │
─────────┴────────────    ─────────┴──────────────
[infra] Redis :6379         [infra] PostgreSQL :5432
                             ▲
                             │
────────────────────────────────────────────────────────────
[services/etl-service]
┌──────────────────────────────────────────────────────┐
│ Spark ETL (Airflow 트리거)                           │
│   ├─ MongoDB or S3 → 원시 데이터 로딩                │
│   ├─ 기술 트렌드/공고 추이 분석                      │
│   ├─ PostgreSQL & Redshift로 저장                   │
└──────────────────────────────────────────────────────┘
                             ▲
                             │ Kafka 메시지 기반 배치 트리거
────────────────────────────────────────────────────────────
[infra] Kafka (KRaft 모드) :9092
                             ▲
       ┌─────────────────────┴─────────────────────┐
       │                                           │
[services/crawler-service]                [services/api-service]
┌────────────────────────────┐           ┌────────────────────────────┐
│ Crawler                    │           │ API-Service                │ :8000
│ (채용공고 → Kafka batch)   │           │ (유저 입력 → Kafka stream) │
└────────────────────────────┘           └────────────────────────────┘
       ▲                                           │
       │ 채용공고 수집                              │ 사용자 입력 이벤트
       ▼                                           ▼
Kafka batch_topic                          Kafka stream_topic
       │                                           │
       ▼                                           ▼
───────────────                        ─────────────────────────
[services/consumer-service]           [services/consumer-service]
┌────────────────────────────┐        ┌────────────────────────────┐
│ Batch Consumer             │        │ Stream Consumer            │
│ (Kafka → MongoDB / S3)     │        │ (Kafka → Redis or ES)      │
└────────────────────────────┘        └────────────────────────────┘

```
