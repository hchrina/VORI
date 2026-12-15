# VORI — 보이는 리포트

> 쓴 돈의 **이유**를 묻고 하루 소비를 규칙으로 판정하는 가계부에, 아낀 만큼 자라는 펫을 붙인 웹앱이다.
> 동양미래대학교 컴퓨터소프트웨어공학과 2026 졸업작품(4인 팀).

> [!NOTE]
> 이 저장소는 팀 저장소 [jonghdch/VORI](https://github.com/jonghdch/VORI)를 팀원 황채린이 포트폴리오용으로 옮겨 온 사본이다. 커밋 기록은 팀 저장소에서 그대로 가져왔고(이 README 를 고친 커밋만 더 있다), 이슈·PR 토론과 리뷰는 팀 저장소에 있다. 아래 PR 번호는 모두 팀 저장소 기준이다.

| 가계부와 지출 신호등 | 예산을 넘긴 그룹에 이유 묻기 | 사유 인정 뒤 최종 판정 | 펫과 마이룸 |
|:---:|:---:|:---:|:---:|
| <img src="docs/portfolio/wallet.jpg" width="190" alt="가계부 달력과 지출 신호"> | <img src="docs/portfolio/judgment-question.jpg" width="190" alt="펫이 지출 이유를 묻고 사유 칩을 보여 주는 화면"> | <img src="docs/portfolio/judgment-final.jpg" width="190" alt="사유가 인정돼 적정으로 바뀐 최종 판정과 보상"> | <img src="docs/portfolio/myroom.jpg" width="190" alt="펫이 있는 마이룸과 테마 세트 보너스"> |

## 어떤 앱인가

- **가계부와 지출 신호등** — 지출을 직접 입력하거나 영수증 사진으로 기록하면, 같은 스탯 그룹(식비·쇼핑뷰티·문화여가·생활고정비)의 평소 금액과 비교해(EMA·z-score) 초록·노랑·빨강 신호를 붙인다.
- **하루 판정** — 저녁 8시부터 다음 날 새벽 2시까지 「판정하기」가 열린다. 스탯별 예산 봉투(그날 쓸 수 있는 돈)의 85% 이하는 여유, 100% 이하는 적정, 넘으면 초과로 1차 판정한다.
- **이유 묻기** — 예산을 넘긴 그룹은 펫이 단정하지 않는 말투로 이유를 묻는다. 사유 칩을 고르거나 글로 답하면(글은 AI가 사유를 분류) 최종 판정에 반영된다.
- **보상과 성장** — 판정 보상(스탯·코인)은 다음 날 새벽 2시 정산 때 한 번에 준다. 펫은 레벨이 오르며 진화하고 다 자라면 배웅한다. 알 뽑기, 마이룸 가구와 테마 세트 보너스, 칭호·도감이 있다.
- **가입 없이 체험하기** — 예시 기록이 들어 있는 임시 계정으로 바로 써 볼 수 있다(경진대회 게스트용).

판정 계산은 전부 규칙으로 한다. AI(Google Gemini)는 이유를 묻는 문장, 사유 분류, 영수증 인식, 펫 대화 같은 곳에만 쓰고, AI 가 안 될 때도 지출 저장과 답변 저장은 끊기지 않게 대체 경로를 두었다.

## 시스템 구성

<img src="docs/portfolio/architecture.png" width="680" alt="시스템 구성도: React 웹 클라이언트가 REST API와 세션 쿠키로 Spring Boot 백엔드를 부르고, 백엔드가 MySQL 8과 Google Gemini API를 쓴다">

운영 때는 nginx 가 HTTPS 와 프론트 정적 파일을 맡고, 백엔드와 MySQL 은 Docker 컨테이너로 돌렸다. 시간에 맞춰 도는 일은 Spring 스케줄러(Asia/Seoul)로 처리한다 — 20시 판정 열림 알림, 새벽 2시 판정 마감·보상 정산, 0시 10분 전날 일일 리포트, 매월 마지막 날 12시 월간 리포트, 새벽 4시 유예 기간이 지난 탈퇴 계정 삭제.

## 기술 스택

| 영역 | 기술 |
|---|---|
| 백엔드 | Java 17, Spring Boot 3.5 (Web·Data JPA·Security·Validation), Flyway |
| DB | MySQL 8 |
| 프론트엔드 | React 19 (Create React App), React Router 7, Node.js 22 |
| AI | Google Gemini API (문장 생성·임베딩) |
| 운영·도구 | Docker Compose, nginx, GitHub Actions(CI·배포), IntelliJ IDEA·VS Code |

## 팀과 역할

| 이름 | 역할 (최종보고서 「팀 구성 및 역할」) |
|---|---|
| 정다은 (팀장) · [jonghdch](https://github.com/jonghdch) | 백엔드 총괄, 시스템 아키텍처·DB 설계 |
| 황채린 · [hchrina](https://github.com/hchrina) | PM(일정·요구사항·발표 준비, 팀장과 분담), 백엔드 — 지출 기록·이상 지출 판정, Gemini 연동(사유 질문·분류·영수증 인식), 펫·보상·체험하기 API, 프론트엔드 일부 |
| 신동엽 · [sdy3393](https://github.com/sdy3393) | 백엔드·프론트엔드 — 4대 스탯 기반 동물 진화·외형 변화 게임 로직, 업적·칭호 보상과 상점 버프 설계 |
| 김가은 · [ggani0](https://github.com/ggani0) | 프론트엔드·UI/UX — React 반응형 웹 UI 설계, 마이룸·키우기·상점 화면 |

## 내가 맡은 부분 (황채린)

팀 저장소에 머지된 PR 68개를 올렸다(2026년 5월~11월). 그중 주요한 것:

| 분야 | 한 일 | PR |
|---|---|---|
| 지출 신호등 | 지출 등록 API·EMA 통계·Gemini 연동 첫 구현, 신호등 임계값·사유 인정 보상·z-score 범위 바로잡기 | [#3](https://github.com/jonghdch/VORI/pull/3) [#17](https://github.com/jonghdch/VORI/pull/17) |
| 하루 판정 | 하루 소비 판정 첫 버전과 지출 수정, 사유 칩으로 답하기(AI 가 막혀도 답변은 저장), 오늘의 질문·판정 결과 화면 | [#33](https://github.com/jonghdch/VORI/pull/33) [#100](https://github.com/jonghdch/VORI/pull/100) [#118](https://github.com/jonghdch/VORI/pull/118) |
| 영수증 인식 | 영수증 OCR, 업로드 전에 사진을 긴 변 2048px 로 축소, 카드 승인 문자·결제 완료·이체 완료 캡처도 인식 | [#14](https://github.com/jonghdch/VORI/pull/14) [#26](https://github.com/jonghdch/VORI/pull/26) [#73](https://github.com/jonghdch/VORI/pull/73) |
| 카테고리 자동 분류 | 자주 나오는 상호·낱말은 규칙으로, 내가 전에 고른 카테고리는 다시 쓰고, 이름만으로 애매하면 칩으로 묻기 | [#96](https://github.com/jonghdch/VORI/pull/96) [#97](https://github.com/jonghdch/VORI/pull/97) [#98](https://github.com/jonghdch/VORI/pull/98) |
| AI 장애 대응 | 과부하·한도 초과 때 대체 모델로, 한도 소진 안내, AI 대기열이 꽉 차도 지출 저장은 성공, Gemini 가 안 될 때 분류·영수증 보완 | [#60](https://github.com/jonghdch/VORI/pull/60) [#102](https://github.com/jonghdch/VORI/pull/102) [#124](https://github.com/jonghdch/VORI/pull/124) [#139](https://github.com/jonghdch/VORI/pull/139) |
| 펫·게임 백엔드 | 펫·알 뽑기·일일 리포트, 절약 목표·마이룸 가구, 월 예산·칭호, 테마 세트 보너스 | [#11](https://github.com/jonghdch/VORI/pull/11) [#12](https://github.com/jonghdch/VORI/pull/12) [#14](https://github.com/jonghdch/VORI/pull/14) [#16](https://github.com/jonghdch/VORI/pull/16) |
| 서버 안정성 | 동시에 10명이 로그인하면 서버가 30초 멈추던 DB 연결 교착 해결 | [#135](https://github.com/jonghdch/VORI/pull/135) |
| 체험하기 | 「가입 없이 체험하기」 — 경진대회 게스트용 임시 계정 | [#136](https://github.com/jonghdch/VORI/pull/136) |
| 프론트엔드 | 첫 프론트 테스트와 CI 실행, 펫 그림 29장 13.4MB → 0.47MB, 휴대폰에서 잘리던 홈 펫 카드 | [#130](https://github.com/jonghdch/VORI/pull/130) [#134](https://github.com/jonghdch/VORI/pull/134) [#133](https://github.com/jonghdch/VORI/pull/133) |
| 배포·운영 준비 | 배포 전 정리(관리자 기본 비밀번호 제거 등), EC2 + Nginx 배포 점검표, 월말에 깨지던 하루 판정 테스트를 고쳐 CI·배포 복구 | [#121](https://github.com/jonghdch/VORI/pull/121) [#132](https://github.com/jonghdch/VORI/pull/132) [#148](https://github.com/jonghdch/VORI/pull/148) |
| PM·문서 | 시연 스크립트, 최종발표 대본·예상 질문, 문서를 실제 규칙·일정에 맞추기 | [#126](https://github.com/jonghdch/VORI/pull/126) [#138](https://github.com/jonghdch/VORI/pull/138) [#125](https://github.com/jonghdch/VORI/pull/125) |

---

아래는 팀이 개발할 때 쓰던 설명이다.

## 저장소 구조

```
vori/
├── README.md
├── backend/    Spring Boot 3.5 + Java 17
├── frontend/   React 19 (Create React App)
├── deploy/     운영 서버 설정 사본 (docker compose·deploy.sh·nginx)
└── docs/       설계·운영 문서
```

## 첫 빌드 셋업

### 백엔드 (Spring Boot)
이미 만들어져 있다(Gradle Groovy · Java 17 · Spring Boot 3.5, `com.vori.backend`). 생성할 필요 없이:
```bash
cd backend && ./gradlew bootRun   # port 8080
```

> **`.env` 로딩**: `.env`(DB 비밀번호·Gemini 키)는 **repo 루트**에 있다. `bootRun` 은 작업 디렉터리를 repo 루트로 고정해 두었으므로(`build.gradle`) `backend/` 에서 `./gradlew bootRun` 해도 `.env` 를 읽는다. IDE 에서 `BackendApplication` 을 직접 실행할 때는 **Working directory 를 repo 루트로** 잡아야 한다 — 아니면 `.env` 를 못 읽어 DB·AI 연결이 깨진다(로그인 실패 포함).
>
> **Windows 로그인 안 될 때**: DB URL 은 `127.0.0.1` 로 고정돼 있다(Windows 는 `localhost` 를 IPv6 `::1` 로 먼저 해석해 MySQL 연결이 실패할 수 있음). 그래도 안 되면 `.env` 를 **CRLF→LF** 로 저장하고, 본인 MySQL `root` 비밀번호를 `.env` 의 `DB_PASSWORD` 에 명시. 프론트는 `localhost:3000` / `127.0.0.1:3000` 둘 다 허용된다. 시드 관리자 계정은 `seeder/AdminSeeder.java` 가 만들고, 비밀번호는 `.env` 의 `ADMIN_PASSWORD` 다.

### 프론트엔드 (React.js)
이미 만들어져 있다(Create React App). 생성 명령은 필요 없다:
```bash
cd frontend
npm ci && npm start   # port 3000
```

### MySQL
```bash
brew install mysql              # macOS
brew services start mysql
mysql -u root -e "CREATE DATABASE vori;"
```

## 새 환경에서 실행 (클론 후)

repo 를 클론한 새 PC(팀원·다른 OS)에서 돌릴 때. **"환경 준비"는 사람이 1회, 그 다음은 백엔드가 자동.**

### 1회 수동 준비 (이게 안 되면 백엔드가 부팅 중 죽음 → 로그인 포함 전부 실패)
0. **Node.js 22 설치** — 버전 기준은 `frontend/.nvmrc`(22). 먼저 `node -v` 로 확인하고 `v22.x.x` 면 건너뛴다
   - **Windows (팀 기본)** — 둘 중 하나
     - Node 를 하나만 쓸 때: [nodejs.org 다운로드](https://nodejs.org/en/download) 에서 버전을 **v22** 로 골라 설치 파일(.msi)로 설치.
       첫 화면 버튼은 최신 LTS(24)라서 그대로 받으면 22 가 아니다
     - 여러 버전을 오갈 때: [nvm-windows](https://github.com/coreybutler/nvm-windows) 설치 후 PowerShell 에서 `nvm install 22` → `nvm use 22`.
       nvm-windows 는 `.nvmrc` 를 읽지 않으므로 버전 `22` 를 직접 적는다. `nvm use` 는 관리자 권한 터미널이 필요할 수 있다
   - macOS: `cd frontend && nvm install && nvm use` (nvm 이 `.nvmrc` 를 읽는다)
   - 설치 뒤 **새 터미널**에서 `node -v` 가 `v22.x.x` 인지 확인
   - 다른 버전(특히 npm 11 이 붙은 Node 24 이상)으로 라이브러리를 추가하면 lock 파일이 CI(Node 22)와 어긋나 `npm ci` 가 실패할 수 있다
1. **MySQL 설치 + 실행**
   - macOS: `brew install mysql && brew services start mysql`
   - Windows: MySQL Installer 설치 후 MySQL 서비스 시작
2. **DB 생성**: `mysql -u root -p -e "CREATE DATABASE vori;"` (테이블이 아니라 DB 자체. Flyway 가 DB 는 안 만든다)
3. **`.env` 작성** — repo 루트에 `.env.example` 복사 후 값 채우기
   - `DB_USERNAME` / `DB_PASSWORD` = 본인 MySQL 계정 (Windows root 는 보통 비밀번호 있음 → 반드시 명시)
   - `GEMINI_API_KEY` = 본인 키
   - `ADMIN_PASSWORD` = 관리자 계정 비밀번호(로컬은 시연 스크립트와 맞춰 `1234`). **비우면 관리자 계정을 만들지 않는다**
4. **백엔드 실행** — `cd backend && ./gradlew bootRun` (IDE 직접 실행 시엔 Working directory 를 repo 루트로)
5. **프론트엔드**: `cd frontend && npm ci && npm start`
   - `npm ci` 는 `package-lock.json` 그대로 설치하고 lock 을 바꾸지 않는다. 라이브러리를 **추가할 때만** `npm install <이름>` 후 lock 까지 커밋

### 백엔드가 자동으로 하는 것 (위 준비가 끝났으면)
- MySQL 커넥션 풀 생성·연결
- Flyway 마이그레이션 자동 실행 → 테이블 생성/검증
- 시드 자동 생성 — 관리자 계정(`seeder/AdminSeeder.java`). 비밀번호는 `.env` 의 `ADMIN_PASSWORD`, 값이 없으면 관리자를 만들지 않는다(이미 있는 관리자는 그대로)

### 배포 (졸업작품 기간)

졸업작품 기간에는 팀 서버에 Docker 로 배포해 운영했다. nginx 가 프론트 정적 빌드(`frontend/build`)를 서빙하고 `/api/` 를 백엔드(Spring Boot, prod 프로필) → MySQL 8.4 로 넘긴다. 배포는 main 머지 → CI 통과 → GitHub Actions(`.github/workflows/deploy.yml`)가 서버의 `deploy.sh` 를 실행(git pull → 바뀐 쪽만 빌드·재기동)하는 방식이었다. 구성·절차·롤백은 [`docs/deploy-checklist.md`](docs/deploy-checklist.md), 서버 설정 파일 사본은 [`deploy/`](deploy/README.md). 이 사본 저장소에서는 GitHub Actions 를 꺼 두었다.

> Windows 에서 로그인 안 될 때 트러블슈팅은 위 [백엔드 셋업](#백엔드-spring-boot) 주의 박스 참조.

### 초기 세팅 파일 (`.env`)

비밀값은 코드가 아니라 repo 루트의 `.env` 에 둔다. **`.env` 는 gitignore(절대 커밋 X)**, 공유되는 건 키 이름만 담은 **`.env.example`** 뿐이다. 새 환경에서는 이걸 복사해서 채운다:

```bash
cp .env.example .env   # repo 루트에서
```

| 키 | 필수 | 설명 |
|----|------|------|
| `DB_USERNAME` | ✅ | MySQL 계정 (기본 `root`) |
| `DB_PASSWORD` | ✅ | MySQL 비밀번호 (Windows root 는 보통 비번 있음 → 반드시 명시. 없으면 빈 값) |
| `ADMIN_PASSWORD` | — | 관리자 계정 첫 생성 비밀번호. 비우면 관리자를 만들지 않는다. 로컬 예시 `1234`, 운영은 길고 다른 값 |
| `GEMINI_API_KEY` | ✅ | Gemini 키 — https://aistudio.google.com/app/apikey |
| `GEMINI_MODEL` | — | 질문·코멘트·사유 분류·영수증 모델 (기본 `gemini-3.6-flash`) |
| `GEMINI_FALLBACK_MODELS` | — | 주 모델이 과부하(5xx)·한도 초과(429)·은퇴(404)일 때 차례로 쓸 모델, 쉼표 구분 (기본 `gemini-3.5-flash`, 비우면 대체 없음) |
| `GEMINI_EMBEDDING_MODEL` | — | 카테고리 자동 분류 임베딩 모델 (기본 `gemini-embedding-001`, 대체 없음) |
| `GOOGLE_CLIENT_ID` | — | 구글 로그인용 OAuth 클라이언트 ID. 비우면 구글 로그인만 꺼진다(503). `frontend/.env.local` 의 `REACT_APP_GOOGLE_CLIENT_ID` 와 같은 값 |

> 백엔드는 `spring.config.import` 로 `.env` 를 **repo 루트 기준 상대경로**로 읽는다. 그래서 백엔드는 항상 **repo 루트를 작업 디렉터리로** 실행해야 한다(위 1회 준비 4번).
> 편집기에서 `.env` 저장 시 **줄바꿈은 LF** 로 (CRLF 면 값 끝에 `\r` 이 붙어 DB 비번이 깨질 수 있음).

## Docker 로 실행

Node·Java·MySQL 을 따로 설치하지 않고 프론트·백엔드·MySQL 을 컨테이너 3개로 띄운다. 로컬 확인과 시연 연습용이고 배포 서버는 `deploy/` 구성을 쓴다.

1. [Docker Desktop](https://www.docker.com/products/docker-desktop/) 을 설치하고 실행한다 (macOS 는 OrbStack 도 된다)
2. repo 루트에 `.env` 를 만든다. 이미 있으면 건너뛴다
   - Windows (PowerShell): `Copy-Item .env.example .env`
   - macOS: `cp .env.example .env`
3. repo 루트에서 실행한다

```bash
docker compose up -d --build
```

첫 빌드는 몇 분 걸린다. 끝나면 http://localhost:3000 으로 접속한다.

| 컨테이너 | PC 에서 접속하는 주소 | 설명 |
|---|---|---|
| `frontend` | `localhost:3000` | React 빌드 + Nginx. `/api` 를 백엔드로 넘긴다 |
| `backend` | `localhost:8080` | Spring Boot. `.env` 를 읽고 DB 접속만 `db` 컨테이너로 고정한다 |
| `db` | `127.0.0.1:3307` (계정 `vori` / 비밀번호 `vori`) | MySQL 8.4. PC 에 깔린 MySQL 과 데이터가 분리된다 |

| 명령 | 하는 일 |
|---|---|
| `docker compose logs -f backend` | 백엔드 로그 보기 |
| `docker compose up -d --build` | 코드를 바꾼 뒤 다시 빌드해서 띄우기 |
| `docker compose down` | 끄기. 데이터는 남는다 |
| `docker compose down -v` | 끄고 **DB 데이터까지 삭제** |

- **포트가 겹칠 때**: `npm start`·`bootRun` 으로 띄운 개발 서버가 3000·8080 을 쓰고 있으면 먼저 끈다. 같이 켜 두려면 `.env` 에 `FRONTEND_PORT`·`BACKEND_PORT`·`DB_PORT` 를 적는다
- **DB 는 빈 상태로 시작한다**: Flyway 가 테이블을 만들고 관리자 계정은 `.env` 의 `ADMIN_PASSWORD` 로 생긴다. 시연 데이터가 필요하면 `python scripts/demo_seed.py` 를 실행한다
- **프론트 설정값**: `frontend/.env.local` 은 읽지 않는다. 구글 로그인은 루트 `.env` 의 `GOOGLE_CLIENT_ID`, AI 판정 시각은 `REACT_APP_AI_ACTIVE_FROM_HOUR` 를 쓰고 값을 바꾸면 `--build` 로 다시 빌드한다

## 파일별 역할 가이드

---

### 🟦 backend/ (Spring Boot)

**패키징 컨벤션**: 기능 단위 (feature-based) — 한 도메인 폴더 안에 controller·service·entity·repository·dto·enum 을 함께 둔다. 한 기능 고치려면 한 폴더만 보면 됨.

#### 작업해야 하는 파일

| 파일 | 역할 | 할 일 |
|------|------|-------|
| `build.gradle` | 빌드·의존성 정의 | 새 라이브러리 추가 시 `dependencies { ... }`에 한 줄 |
| `src/main/resources/application.properties` | Spring 설정 | DB 연결·API 키 등 추가 |
| `src/main/resources/db/migration/V<N>__<설명>.sql` | Flyway 마이그레이션 | 스키마 변경 시 새 V 파일 추가 (V1 절대 수정 X) |
| `src/test/.../BackendApplicationTests.java` | 컨텍스트 로드 테스트 | 도메인 패키지 미러링해서 비즈 로직 테스트 추가 |

`application.properties` 주요 설정:
```properties
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/vori?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD:}
spring.jpa.hibernate.ddl-auto=validate
spring.flyway.enabled=true
server.servlet.session.timeout=1h
gemini.api.key=${GEMINI_API_KEY}
```
> API 키·비밀번호는 `.env` 또는 환경변수로. 평문 커밋 금지.

#### 손 안 대는 파일

| 파일 | 역할 |
|------|------|
| `settings.gradle` | 루트 프로젝트 이름 (`backend`) |
| `gradlew` / `gradlew.bat` / `gradle/wrapper/` | Gradle Wrapper (팀원이 Gradle 설치 안 해도 빌드 가능) |
| `src/main/java/com/vori/backend/BackendApplication.java` | Spring Boot 진입점 (`main()` 하나) |
| `.gitignore` | `build/`·`.gradle/` 등 빌드 산출물 제외 |
| `.gitattributes` | 줄바꿈 (CRLF/LF) 통일 |

#### 도메인 패키지 (`src/main/java/com/vori/backend/`)

| 패키지 | 책임 |
|---|---|
| `admin/` | 관리자 기능(AI 사용량 등) |
| `attendance/` | 출석 |
| `auth/` | 인증·세션 |
| `budget/` | 월 예산 |
| `category/` | 지출 카테고리·자동 분류 |
| `common/` | 여러 도메인 공용 enum·유틸 |
| `config/` | 환경 설정(SecurityConfig 등) |
| `expense/` | 지출 |
| `furniture/` | 사용자 가구 |
| `gemini/` | Gemini API 클라이언트 |
| `goal/` | 절약 목표 |
| `home/` | 홈 대시보드 |
| `income/` | 수입 |
| `inquiry/` | AI 사유 질문 |
| `judgment/` | 판정(합리성 시그널) |
| `ledger/` | 가계부 조회·저장 |
| `notification/` | 알림 |
| `onboarding/` | 온보딩·튜토리얼 |
| `paymentinstrument/` | 결제수단 |
| `pet/` | 펫·알·가챠·성장·대화 |
| `pettitle/` | 펫 칭호 |
| `receipt/` | 영수증 OCR |
| `report/` | 일일·월 리포트 |
| `sanction/` | 제재 |
| `savings/` | 저축 |
| `seeder/` | 초기 데이터 시더 |
| `stats/` | EMA 통계 |
| `theme/` | 테마 마스터 |
| `title/` | 사용자 칭호 |
| `user/` | 사용자 도메인 |

각 패키지의 상세 파일 구성은 코드를 본다.

#### 각 도메인 안 파일 패턴

```
<도메인>/
├── <Entity>.java            JPA @Entity (테이블 매핑)
├── <Entity>Repository.java  DAO (extends JpaRepository<T, ID>)
├── <Entity>Service.java     비즈 로직 (필요한 경우)
├── <Entity>Controller.java  REST API (필요한 경우)
├── <Enum>.java              해당 도메인 전용 enum (있는 경우)
└── dto/                     요청/응답 DTO (외부 노출 도메인만)
```

#### 새 기능 추가 시 예시

지출 등록 기능을 만든다면 `expense/` 폴더에 다음을 추가:
- `ExpenseController.java` — `POST /api/expenses` 등 REST 엔드포인트
- `ExpenseService.java` — 비즈 로직 (z-score 산출·신호등 판정 등)
- `dto/ExpenseCreateRequest.java`, `dto/ExpenseResponse.java`
- `Expense.java` 와 `ExpenseRepository.java` 는 이미 있음 (재사용)

---

### 🟩 frontend/ (React)

**라우팅**: React Router v7 의 `BrowserRouter` 사용. 페이지 전환마다 URL 이 바뀌며 브라우저 뒤로가기·새로고침·링크 공유 모두 동작.

전체 화면 목록·경로·인증 여부는 [`docs/screens/README.md`](docs/screens/README.md)를 본다.

`App.js` 가 `BrowserRouter` 안에 `<Routes>` 정의 + 사용자 인증 state(`user`) 보유 + 첫 진입 시 `me()` 호출로 세션 복원. `ProtectedRoute` 컴포넌트가 인증 필요 화면을 가드.

페이지 안에서 다른 페이지로 이동할 땐 `useNavigate()` 훅 사용:

```jsx
import { useNavigate } from "react-router-dom";
const navigate = useNavigate();
navigate("/login");
```

#### 작업해야 하는 파일

| 파일 | 역할 | 할 일 |
|------|------|-------|
| `package.json` | npm 의존성·스크립트 | 라이브러리 추가 시 `npm install <name>` (예: `axios`) |
| `public/index.html` | HTML 템플릿 | `<title>VORI</title>`로 변경 정도 |
| `src/index.js` | React 진입점 (`<App />` mount) | 거의 손댈 일 없음 |
| `src/index.css` | 전역 스타일 | 디자인 시스템(색·폰트) 정의 |
| `src/App.js` | 최상위 컴포넌트 | `BrowserRouter` + `<Routes>` 정의. 새 페이지 추가 시 `<Route>` 한 줄 추가 |
| `src/App.css` | App 컴포넌트 스타일 | 갈아엎기 |

#### 손 안 대는 / 자동 생성

| 파일 | 역할 |
|------|------|
| `package-lock.json` | npm 잠금 파일 (**수동 편집 금지**, 자동 생성) |
| `src/reportWebVitals.js` · `src/setupTests.js` | CRA 기본 유틸 |

#### 디자인 나오면 교체

| 파일 | 비고 |
|------|------|
| `public/favicon.ico` · `logo192.png` · `logo512.png` · `manifest.json` · `robots.txt` | 정적 자산 |
| `src/logo.svg` | React 기본 로고 |

#### 새로 만들 폴더 (`src/` 아래)

| 폴더 | 역할 | 예시 |
|------|------|------|
| `pages/` | 페이지 단위 컴포넌트 | `Home`, `Wallet`(가계부 조회 + 소비 분석 이벤트), `WalletEntry`(작성 2-step), `Admin`, `Settings` |
| `components/` | 재사용 컴포넌트 | `AppShell`(상단바+사이드바 셸), `AppRightSidebar` |
| `api/` | 백엔드 호출 함수 | axios wrapper |
| `hooks/` | 커스텀 훅 | `useAuth`, `useExpense` |
| `styles/` | 공통 CSS | 변수·믹스인 |

---

## 관련 문서

문서의 현재성·용도별 구분은 [`docs/README.md`](docs/README.md)를 먼저 본다.

| 문서 | 내용 |
|---|---|
| [`DATABASE.md`](DATABASE.md) | DB 셋업·Flyway·application.properties·트러블슈팅 |
| [`docs/architecture.md`](docs/architecture.md) | 시스템 경계·외부 의존·통신 규약·큰 그림 데이터 흐름 |
| [`docs/backend-flow.md`](docs/backend-flow.md) | 요청·응답 흐름·레이어 책임·신규 기능 추가 체크리스트 |
| [`docs/domain.md`](docs/domain.md) | 비즈 룰·계산식·상태머신·용어집 (Service 짤 때 SSOT) |
| [`docs/judgment-flow.md`](docs/judgment-flow.md) | 하루 판정 흐름 — 판정하기·1차 판정·사유 답변·최종 판정·새벽 정산 |
| [`docs/db-spec.md`](docs/db-spec.md) | 테이블 18종 명세 + 변경 이력 |
| [`docs/signup-flow.md`](docs/signup-flow.md) | 회원가입 중 소비 프로필 5단계 수집·온보딩 연결 설계 |
| [`docs/tutorial-flow.md`](docs/tutorial-flow.md) | 신규 사용자 온보딩·인앱 튜토리얼 사용자 흐름 설계 |
| [`docs/roadmap.md`](docs/roadmap.md) | 설계 철학·향후 확장·우선순위 |
| [`docs/market-research.md`](docs/market-research.md) | 시장·경쟁 분석과 구현 배경 |
| [`docs/plan-vs-reality.md`](docs/plan-vs-reality.md) | 초기 기획과 실제 구현의 차이 |
| [`docs/deploy-checklist.md`](docs/deploy-checklist.md) | 운영 배포(도커) — 구성·배포·롤백·백업·시연 설정 |
| [`docs/final-demo-plan.md`](docs/final-demo-plan.md) | 11월 시연 계획(최종발표·경진대회) |
| [`docs/demo-plan.md`](docs/demo-plan.md) | 중간발표 시연 계획(기록용) |
