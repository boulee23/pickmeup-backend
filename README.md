# PickMeUp Backend

모임 사진 공유 서비스 픽미업(PickMeUp)의 백엔드 레포지토리입니다.

## 기술 스택

| 구분 | 버전 |
|---|---|
| Java | 21 |
| Spring Boot | 4.2.1 (Gradle) |
| MySQL | 8.4 (Docker) |
| API 문서 | springdoc-openapi 3.3.1 (Swagger UI) |

## 시작하기

### 1. 미리 설치할 것

- Java 21
- Docker Desktop (실행할 때 켜 두기)

Gradle과 라이브러리는 처음 실행할 때 자동으로 받아집니다.

### 2. 프로젝트 받기

```bash
git clone https://github.com/DEPth-pickmeup/pickmeup-backend.git
cd pickmeup-backend
```

### 3. 환경 변수 설정

```bash
cp .env.example .env
```

`.env` 파일을 열고 비밀번호 두 개를 채웁니다. 내 컴퓨터에서만 쓰는 값이라 각자 자유롭게 정하면 됩니다. `$`나 `#`은 오류가 날 수 있으니 영문과 숫자만 사용해주세요.

| 이름 | 설명 | 기본값        |
|---|---|------------|
| `DB_PORT` | 내 컴퓨터에서 MySQL에 접속할 포트 | `3306`     |
| `DB_NAME` | 데이터베이스 이름 | `pickmeup` |
| `DB_USERNAME` | DB 사용자 이름 | `pickmeup` |
| `DB_PASSWORD` | DB 사용자 비밀번호 | 직접 입력      |
| `DB_ROOT_PASSWORD` | DB 관리자(root) 비밀번호 | 직접 입력      |

> `.env`는 비밀번호가 들어 있어 깃에 올라가지 않게 주의해 주세요! 새 환경 변수를 추가했다면 `.env.example`에도 이름을 추가해 주세요.

### 4. 실행

```bash
docker compose up -d
```

DB를 처음 켰을 때는 준비 시간이 필요하니 30초쯤 뒤에 서버를 실행해주세요.

```bash
# Mac / Linux
./gradlew bootRun

# Windows (PowerShell)
.\gradlew.bat bootRun
```

로그에 `Started BackendApplication`이 나오고 http://localhost:8080/swagger-ui.html 이 열리면 성공입니다.

진행률이 80%쯤에서 멈춘 것처럼 보이는 것은 서버가 켜져 있는 상태라 정상입니다.

## 자주 쓰는 명령어

| 상황 | 명령어 |
|---|---|
| DB 켜기 | `docker compose up -d` |
| DB 상태 확인 | `docker compose ps` |
| DB 끄기 (데이터 유지) | `docker compose stop` |
| DB 초기화 (**데이터 전부 삭제**) | `docker compose down -v` |
| 서버 실행 | `./gradlew bootRun` |
| 서버 끄기 | `Ctrl + C` |
| 테스트 포함 빌드 (DB가 켜져 있어야 함) | `./gradlew build` |

## 문제 해결

| 증상 | 해결 방법 |
|---|---|
| `port is already allocated`, `address already in use` | 3306 포트를 다른 MySQL이 쓰는 중입니다. `.env`의 `DB_PORT`를 `3307`로 바꾸고 `docker compose up -d`를 다시 실행합니다. |
| `Cannot connect to the Docker daemon` | Docker Desktop을 켭니다. |
| `Communications link failure` | DB가 꺼져 있거나 아직 준비 중입니다. `docker compose ps`로 확인하고 잠시 뒤 다시 실행합니다. |
| `Access denied for user` | DB를 처음 켠 뒤에 `.env`의 비밀번호를 바꾼 경우입니다. 원래 비밀번호로 되돌리거나, `docker compose down -v`로 초기화한 뒤 다시 켭니다. |
| `Could not resolve placeholder 'DB_PORT'` | `.env` 파일이 프로젝트 최상위 폴더에 있는지 확인합니다. |
| `Port 8080 was already in use` | 이미 실행 중인 서버를 끄고 다시 실행합니다. |
