# 핀모아 (PinMoa)

UMC 2026 THE_LIMITS Hackathon에서 mesh-letato 팀이 만든 지도 앱입니다. 인스타그램에서 찾은 맛집이나 카페를 친구들과 같은 지도에 저장할 수 있습니다. 앱에서는 이 공유 지도를 스페이스라고 부릅니다.

## 담당한 부분

백엔드에서 회원 관리와 인증, 스페이스 초대 코드로 참여하는 기능, 장소 검색과 저장을 맡았습니다.

- [UserService](core-service/src/main/java/com/pinmoa/core/user/service/UserService.java) — 이메일 회원가입, 로그인, 회원 정보 수정 및 탈퇴, JWT 재발급
- [SpaceService](core-service/src/main/java/com/pinmoa/core/space/service/SpaceService.java) — 초대 코드로 스페이스 조회, 중복 참여 확인
- [KakaoPlaceClient](core-service/src/main/java/com/pinmoa/core/place/client/KakaoPlaceClient.java) — 카카오 로컬 API로 장소 검색
- [PlaceService](core-service/src/main/java/com/pinmoa/core/place/service/PlaceService.java#L39-L68) — 검색한 장소를 여러 스페이스에 한 번에 저장

### 장소 저장

같은 카페를 여러 스페이스에 담을 수 있어서 장소 정보(`Place`)와 각 스페이스에 누가 저장했는지(`SavedPlace`)를 따로 관리했습니다.

`savePlace`는 카카오 장소 ID로 먼저 DB를 조회합니다. 이미 등록된 카페라면 기존 `Place`를 그대로 쓰고, 선택한 스페이스마다 `SavedPlace`만 추가합니다. 여러 곳을 선택했을 때 한 곳이라도 이미 저장된 장소라면 요청 전체를 롤백합니다.

## 개발 환경

Java 17, Spring Boot, Spring Security, PostgreSQL, H2

<details>
<summary>로컬 실행 방법</summary>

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

</details>
