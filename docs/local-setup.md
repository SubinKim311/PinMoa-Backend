# 로컬 실행

JDK 17과 Docker를 준비하고 각 터미널에 환경 변수를 설정합니다. Gateway와 Core에는 같은 `JWT_SECRET`을 사용합니다. Core와 Link에는 `KAKAO_API_KEY`, Link에는 `GEMINI_API_KEY`가 필요합니다. 실제 키는 로컬 환경에서만 관리하세요.

```sh
docker compose -f docker-compose.dev.yml up -d
```

아래 명령을 각각 별도 터미널에서 실행합니다. Windows에서는 `./gradlew` 대신 `.\gradlew.bat`을 사용합니다.

```sh
./gradlew :core-service:bootRun
./gradlew :link-service:bootRun
./gradlew :api-gateway:bootRun
```

기본 설정에서 Core는 메모리 DB인 H2를 사용하고 Link는 Docker로 실행한 PostgreSQL을 사용합니다. Gateway가 실행되면 [Swagger UI](http://localhost:8080/swagger-ui.html)에서 API 목록을 볼 수 있습니다.
