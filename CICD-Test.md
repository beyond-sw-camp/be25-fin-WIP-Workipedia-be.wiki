# CI / CD

Workipedia의 CI/CD는 **GitHub Actions** 기반으로 구성되어 있으며, 레포별로 자기 파이프라인을 소유한다.

- **`Workipedia-be`** : 백엔드 이미지를 빌드해 GHCR에 push하고, 운영 EC2에 SSH로 배포한다.
- **`Workipedia-fe`** : Vue 정적 파일을 빌드해 S3에 업로드하고 CloudFront 캐시를 무효화한다.
- **`Workipedia-ai`** : FastAPI 이미지를 빌드해 GHCR에 push하고, AI EC2에 SSH로 배포한다.
- **`Workipedia-infra`** : 배포 경계(런타임 환경, Docker Compose)를 소유하고 Compose 문법을 검증한다.

즉, 코드 레포는 " **산출물(이미지/정적 파일)을 만들어 올리는 것**"까지 책임지고,
infra 레포는 "**그 산출물을 서버에서 어떻게 띄우는지**"를 책임진다.

---

## 0️⃣ 사용 기술 스택

| 분류 | 기술 |
|---|---|
| 💻 OS | Ubuntu 26.04 LTS, Linux |
| 🏗 Container | Docker, Docker Compose |
| 🔄 CI/CD | GitHub Actions, GHCR, Shell Deploy Script |
| ☁️ Cloud | AWS EC2, S3, CloudFront, ALB, RDS MariaDB |
| 🌐 DNS/CDN | Cloudflare DNS, AWS CloudFront |
| 🗄 Database | AWS RDS MariaDB |
| ⚡ Cache | Redis |
| 🔎 Search | Elasticsearch (nori analyzer) |
| 🧠 AI Serving | FastAPI on EC2, Docker Compose (Python 3.14) |
| 🧬 Vector DB | Qdrant on EC2, Docker Compose |
| 📦 Registry | GitHub Container Registry (GHCR) |
| 📁 Object Storage | AWS S3 Upload Bucket |
| 🖥 Frontend | Vue 3, Vite, Node.js 24 |

> 백엔드 런타임은 Java 21 / Spring Boot 3.5.14 이며, BE EC2(`t3.large`)에서 Docker Compose로
> `backend`, `redis`, `elasticsearch` 컨테이너를 함께 구동한다.
> AI 런타임은 Python 3.14 / FastAPI 이며, 별도 AI EC2에서 Docker Compose로 구동한다.
> 프론트엔드는 컨테이너 없이 S3 정적 호스팅 + CloudFront로 서비스한다.

---

## 1️⃣ 왜 GitHub Actions 인가 (vs Jenkins)

| 항목 | Jenkins | GitHub Actions (채택) |
|---|---|---|
| 인프라 | 별도 서버/컨테이너 상시 운영 필요 | 별도 빌드 서버 불필요 (GitHub 호스팅 러너) |
| 설정 | 플러그인 관리·Job 구성 부담 | 레포 내 YAML 한 파일로 관리 |
| 코드와의 거리 | 외부 도구 | 레포·PR·브랜치와 네이티브 통합 |
| 5인 팀 운영 | 관리 비용 큼 | 관리 비용 거의 없음 |

5인 팀 규모에서 **별도 빌드 인프라를 두지 않고**, 레포 변경과 가장 가깝게 파이프라인을 두기 위해 GitHub Actions를 선택했다.

---

## 2️⃣ 전체 파이프라인 개요

```text
                  [ PR → dev/main ]                 [ push → main ]
                          │                                │
   BE  ───────────  check.yml (bootJar 검증) ───────  deploy.yml ── build → GHCR push → SSH 배포
   FE  ───────────  check.yml (build 검증) ─────────  deploy.yml ── build → S3 sync → CloudFront 무효화
   AI  ───────────  check.yml (import 검증) ────────  deploy.yml ── build → GHCR push → SSH 배포
   Infra ─────────  validate.yml (compose 검증) ─────  (배포 경계 / 서버에서 deploy.sh 실행)
```

- **CI(검증)**: PR이 올라오면 각 레포의 `check.yml`(BE/FE/AI) / `validate.yml`(infra)이 빌드·문법 검증을 수행한다.
- **CD(배포)**: `main`에 push되면 각 레포의 `deploy.yml`이 산출물을 빌드해 운영 환경에 반영한다.

---

## 3️⃣ CI 파이프라인 — 빌드 검증 (`check.yml`)

PR(`dev`, `main` 대상)이 생성되면 실행되어, 머지 전에 **빌드가 깨지지 않는지** 확인하는 게이트 역할을 한다.

### Backend Check (`Workipedia-be`)

1. **Checkout** — 레포 코드를 체크아웃한다. (`actions/checkout@v4`)
2. **Set up Java** — Temurin JDK 21을 설치하고 Gradle 캐시를 활성화한다.
3. **Grant execute permission** — `gradlew`에 실행 권한을 부여한다.
4. **Build backend** — `./gradlew clean bootJar --no-daemon`으로 실행 가능한 JAR이 빌드되는지 검증한다.

### Frontend Check (`Workipedia-fe`)

1. **Checkout** — 레포 코드를 체크아웃한다.
2. **Set up Node.js** — Node.js 24를 설치하고 npm 캐시를 활성화한다.
3. **Install dependencies** — `npm ci`로 의존성을 설치한다.
4. **Type-check and build** — `npm run build`로 타입 체크와 빌드가 통과하는지 검증한다.

### AI Check (`Workipedia-ai`)

1. **Checkout** — 레포 코드를 체크아웃한다.
2. **Set up Python** — Python 3.14를 설치하고 pip 캐시를 활성화한다.
3. **Install dependencies** — `pip install -r requirements.txt`로 의존성을 설치한다.
4. **Check import** — `python -c "from app.main import app"`으로 FastAPI 앱이 정상 로딩되는지 검증한다. (`LLM_PROVIDER`, `EMBEDDING_PROVIDER`, `QDRANT_HOST/PORT`를 검증용 값으로 주입)

> 빌드가 실패하면 PR 체크가 실패로 표시되어 머지를 막는다.

[이미지: PR 화면의 Backend / Frontend / AI Check ✅ 통과 표시]

---

## 4️⃣ Backend CD 파이프라인 — Build and Deploy (`deploy.yml`)

<details>

`main` 브랜치에 push되면 실행된다.
`concurrency: production-deploy` + `cancel-in-progress: false`로 묶여 있어 **동시 배포가 겹치지 않도록** 직렬화되며, 진행 중인 배포를 중간에 끊지 않는다.

### 🅰️ Job 1. Build and Push (이미지 빌드)

1. **Checkout** — 코드 체크아웃
2. **Set up Docker Buildx** — 멀티 캐시 빌드 환경 구성
3. **Log in to GHCR** — `GITHUB_TOKEN`으로 GHCR 로그인
4. **Build and push image** — 백엔드 이미지를 빌드해 GHCR에 push
   - 태그: `:${{ github.sha }}` (커밋 SHA) + `:latest`
   - GitHub Actions 캐시(`type=gha`)로 빌드 속도 향상
5. **Build and push Elasticsearch image** — `nori` analyzer가 포함된 커스텀 ES 이미지(`8.18.8`)를 빌드해 push

> 운영에서는 변경 가능한 `latest`가 아니라 **commit SHA 태그**로 배포해 어떤 커밋이 떠 있는지 추적 가능하게 한다.

### 🅱️ Job 2. Deploy (서버 배포)

`build` Job 성공 후 실행되며, `timeout-minutes: 15` 제한이 걸려 있다.

1. **Configure SSH** — 배포용 SSH 키를 등록하고 `known_hosts`를 설정한다. (호스트/포트/키는 모두 GitHub Secrets)
2. **Log in to GHCR on server** — 운영 서버에서 GHCR에 로그인해 비공개 이미지를 pull할 수 있게 한다.
3. **Deploy backend** — SSH로 운영 서버에 접속해 다음을 수행한다.
   - infra 레포 디렉터리에서 `git pull --ff-only`로 최신 Compose/스크립트 동기화
   - `./scripts/deploy.sh be` 실행 → Compose `config 검증 → pull → up -d → ps`
   - **헬스체크**: `/actuator/health`가 `"status":"UP"`이 될 때까지 10초 간격으로 최대 30회(약 5분) 폴링
   - 정상 기동 시 `docker image prune -f`로 이전 이미지 정리 후 종료
   - **실패 시** backend 컨테이너 로그 200줄을 출력하고 비정상 종료(exit 1)

[이미지: GitHub Actions의 build → deploy Job 성공 화면]
[이미지: 서버에서 docker compose ps로 backend/redis/elasticsearch healthy 상태]

</details>
---

## 5️⃣ Frontend CD 파이프라인 — Build and Deploy Frontend (`deploy.yml`)
<details>

`main` 브랜치에 push되거나 `workflow_dispatch`로 **수동 실행**할 수 있다.
`concurrency: frontend-production-deploy` + `cancel-in-progress: true`로 묶여 있어, **새 배포가 들어오면 진행 중이던 이전 배포는 취소**하고 최신 결과만 반영한다.

백엔드와 달리 **서버 SSH 접속이나 Docker가 없으며**, 빌드한 정적 파일을 S3에 올리고 CDN 캐시를 무효화하는 방식이다.

1. **Checkout** — 코드 체크아웃
2. **Set up Node.js** — Node.js 24 설치 + npm 캐시
3. **Install dependencies** — `npm ci`
4. **Check build environment** — `VITE_API_BASE_URL` 레포 변수가 설정돼 있는지 확인 (없으면 실패)
5. **Build widget** — `npm run build:widget`으로 임베드 위젯 번들 빌드
6. **Build** — `npm run build`로 Vue 앱(`dist/`) 빌드
   - 빌드 시 주입 환경값: `VITE_API_BASE_URL`(repo variable), `VITE_NOTIFICATION_SSE=true`
7. **Configure AWS credentials** — `AWS_ACCESS_KEY` / `AWS_SECRET_KEY` / `AWS_REGION`으로 AWS 인증
8. **Upload dist to S3** — `aws s3 sync dist "s3://$S3_FE_BUCKET/" --delete`로 정적 파일 동기화 (없어진 파일은 삭제)
9. **Invalidate CloudFront** — `CLOUDFRONT_DISTRIBUTION_ID`가 설정돼 있으면 `/*` 경로 캐시 무효화

> S3 sync에 `--delete`가 있어 버킷이 항상 최신 `dist/`와 정확히 일치하며, CloudFront 무효화로 사용자에게 즉시 최신 버전이 노출된다.

**FE 레포 GitHub Secrets / Variables**

| 종류 | 키 | 용도 |
|---|---|---|
| Secret | `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`, `AWS_REGION` | AWS 인증 |
| Secret | `S3_FE_BUCKET` | 정적 파일 업로드 대상 버킷 |
| Secret | `CLOUDFRONT_DISTRIBUTION_ID` | 캐시 무효화 대상 (선택) |
| Variable | `VITE_API_BASE_URL` | 빌드 시 주입되는 API 베이스 URL |

[이미지: GitHub Actions의 Build and Deploy Frontend Job 성공 화면]
[이미지: CloudFront invalidation 완료 / S3 버킷 dist 업로드 결과]

</details>
---

## 6️⃣ AI CD 파이프라인 — Build and Deploy (`deploy.yml`)

<details>

`main` 브랜치에 push되면 실행된다. 구조는 백엔드와 동일하게 **이미지 빌드 → GHCR push → SSH 배포**이며,
`concurrency: production-deploy` + `cancel-in-progress: false`로 동시 배포를 직렬화한다.

### 🅰️ Job 1. Build and Push (이미지 빌드)

1. **Checkout** — 코드 체크아웃
2. **Set up Docker Buildx** — 멀티 캐시 빌드 환경 구성
3. **Log in to GHCR** — `GITHUB_TOKEN`으로 GHCR 로그인
4. **Build and push image** — FastAPI 이미지를 빌드해 GHCR에 push
   - 태그: `:${{ github.sha }}` (커밋 SHA) + `:latest`
   - GitHub Actions 캐시(`type=gha`)로 빌드 속도 향상

### 🅱️ Job 2. Deploy (서버 배포)

`build` Job 성공 후 실행되며, `timeout-minutes: 20` 제한이 걸려 있다.

1. **Configure SSH** — 배포용 SSH 키를 등록하고 `known_hosts`를 설정한다.
2. **Log in to GHCR on AI server** — AI 서버에서 GHCR에 로그인한다.
3. **Deploy AI** — SSH로 AI 서버에 접속해 다음을 수행한다.
   - infra 레포 디렉터리에서 `git pull --ff-only`로 최신화
   - `./scripts/deploy.sh ai` 실행 → AI Compose `config 검증 → pull → up -d → ps`
   - **헬스체크**: `http://127.0.0.1:8000/api/v1/health`가 응답할 때까지 10초 간격으로 최대 40회(약 6.7분) 폴링
   - 정상 기동 시 `docker image prune -f`로 이전 이미지 정리 후 종료
   - **실패 시** ai 컨테이너 로그 200줄을 출력하고 비정상 종료(exit 1)

> AI 임베딩은 컨테이너가 아니라 AI EC2 호스트에 systemd로 설치한 **Ollama**를 사용하며, FastAPI 컨테이너는 `host.docker.internal`로 호스트 Ollama에 접근한다. 벡터 저장소(Qdrant)는 별도 EC2를 사용한다.

[이미지: GitHub Actions의 AI build → deploy Job 성공 화면]
[이미지: AI 서버에서 /api/v1/health 응답 / docker compose ps 상태]
</details>
---

## 7️⃣ Infra 레포와의 분리 — 배포 경계 (`Workipedia-infra`)

코드 레포가 산출물을 만들면, infra 레포가 **그 산출물을 어떤 환경으로 띄울지**를 책임진다.

- `be/docker-compose.yml` — backend, redis, elasticsearch 3개 컨테이너 정의
  - 각 서비스에 **healthcheck** 정의 (redis ping, ES cluster health, backend `/actuator/health`)
  - `depends_on: condition: service_healthy`로 의존 서비스가 정상일 때만 backend 기동
  - 네트워크 분리: 외부 노출용 `app` / 내부 전용 `data`(internal)
- `ai/docker-compose.yml` — FastAPI 컨테이너(`8000`) 정의
- `qdrant/docker-compose.yml` — Qdrant 벡터 DB 컨테이너(`6333`) 정의
- `scripts/deploy.sh <be|ai|qdrant>` — `config → pull → up -d --remove-orphans → ps` 순서로 배포 수행
- `.env`와 secret은 **Git에 올리지 않고** 서버에 직접 배치 (`.env.example` 참고)

### Infra Validate (`validate.yml`)

infra 레포의 PR/push 시 실행되어, `be` / `ai` / `qdrant` Compose 파일을 **matrix로 병렬 검증**한다.

```bash
docker compose config --quiet
```

→ 잘못된 Compose 문법이나 미해석 변수가 운영에 반영되기 전에 차단한다.

---

## 8️⃣ AWS 운영 아키텍처

배포된 산출물이 실제로 동작하는 운영 환경 구조는 다음과 같다.

```text
Cloudflare DNS
  └─> CloudFront
        ├─> S3 FE Bucket (Vue 정적 파일)          ← FE deploy.yml이 업로드
        └─> /api/* ─> ALB ─> BE EC2 (t3.large)
                                ├─ Spring Boot (backend)   ← BE deploy.yml이 배포
                                ├─ Redis (container)
                                ├─ Elasticsearch (container, nori)
                                ├─> RDS MariaDB
                                ├─> S3 Upload Bucket (사용자 업로드)
                                └─> AI EC2 (FastAPI, Docker Compose)   ← AI deploy.yml이 배포
                                       ├─ Ollama (호스트 systemd, 임베딩)
                                       └─> Qdrant EC2 (Vector DB)
```

- **FE**: Vue 빌드 결과(`dist/`)를 S3 FE Bucket에 sync하고 CloudFront로 서비스
- **BE**: CloudFront `/api/*` → ALB → EC2의 Spring Boot(`8080`)로 라우팅
- **DB**: 로컬 컨테이너가 아닌 RDS MariaDB 사용
- **AI/Vector**: AI(FastAPI)와 Qdrant는 각각 별도 EC2에서 Docker Compose로 구동, BE가 AI를 `8000`으로 내부 호출

---

## 9️⃣ 배포 흐름 한눈에 보기

```text
[ Backend ]                    [ AI ]                         [ Frontend ]
push (main)                    push (main)                    push (main)
  └─> deploy.yml                 └─> deploy.yml                  └─> deploy.yml
        ├─ 이미지 → GHCR push          ├─ 이미지 → GHCR push           ├─ npm ci → build:widget → build
        └─ SSH 접속                    └─ SSH 접속                     ├─ S3 sync (--delete)
              ├─ infra git pull              ├─ infra git pull             └─ CloudFront /* 무효화
              ├─ deploy.sh be                ├─ deploy.sh ai
              ├─ /actuator/health 확인        ├─ /api/v1/health 확인
              └─ 성공: 정리 / 실패: 로그       └─ 성공: 정리 / 실패: 로그
```

---

## 🔟 향후 개선 사항

- **배포 알림(Slack 등)**: 현재 워크플로우에는 배포 성공/실패 알림이 없다. 헬스체크 실패 시 Slack/메일 알림 추가 검토.
- **테스트 단계 추가**: 현재 CI는 BE `bootJar` / FE `build` / AI `import` 검증까지만 수행한다. 단위/통합 테스트 단계 추가 검토.
- **롤백 전략**: BE·AI는 SHA 태그 기반 수동 롤백이 가능하나 자동화 미구성. FE는 이전 빌드 산출물 보관/되돌리기 절차 미구성.
