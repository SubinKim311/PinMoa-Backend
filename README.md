# PinMoa · 핀모아

**UMC 2026 THE_LIMITS Hackathon** · 2026년 6월 · 백엔드 개발 [Subin Kim](https://github.com/SubinKim311)

친구가 보낸 카페 영상이 대화창에 묻혀 약속 당일 다시 찾아본 적이 있나요? 핀모아는 SNS에서 발견한 장소를 친구들과 공유하는 지도에 모아 두는 모바일 앱입니다. 함께 쓰는 지도 하나를 **스페이스**라고 부릅니다.

## 내가 구현한 기능

| 사용자 행동 | 백엔드 처리 |
| --- | --- |
| 이메일로 가입하고 로그인하기 | 사용자 정보 관리 API와 JWT 로그인 구현 |
| 로그인 상태로 앱 계속 쓰기 | Spring Security 필터로 요청을 인증하고 Refresh Token으로 Access Token 재발급 |
| 친구가 보낸 초대 코드로 참여하기 | 코드로 스페이스를 찾고 기존 멤버의 중복 가입 방지 |
| 카페를 검색해 여러 지도에 저장하기 | 카카오 장소 검색 API 연동 및 스페이스별 저장 처리 |

### 코드 바로 보기

[로그인 및 토큰 갱신](core-service/src/main/java/com/pinmoa/core/user/service/UserService.java) · [스페이스 참여](core-service/src/main/java/com/pinmoa/core/space/service/SpaceService.java) · [카카오 검색](core-service/src/main/java/com/pinmoa/core/place/client/KakaoPlaceClient.java) · [장소 저장](core-service/src/main/java/com/pinmoa/core/place/service/PlaceService.java)

## 설계 사례 · 같은 카페를 두 지도에 저장한다면?

친구들과 쓰는 ‘주말 맛집’과 개인 지도 ‘작업하기 좋은 카페’에 같은 카페를 담을 수 있어야 합니다. 반면 친구 두 명이 ‘주말 맛집’에 그 카페를 저장해도 지도에는 핀이 하나만 보여야 합니다.

그래서 **장소 정보**와 **스페이스에 저장한 기록**을 분리했습니다. 카카오 장소 ID로 기존 장소를 찾아 재사용하고, 스페이스와 장소의 조합으로 중복을 확인합니다.

| 요청 순서 | 지도 | 장소 | 결과 |
| --- | --- | --- | --- |
| 1 | 주말 맛집 | 카페 A | 장소 생성 후 저장 |
| 2 | 작업하기 좋은 카페 | 카페 A | 기존 장소를 재사용해 저장 |
| 3 | 주말 맛집 | 카페 A | 중복 저장 거절 |

## 팀 서비스 구성

모바일 앱의 요청은 API Gateway를 거칩니다. Core Service는 사용자·스페이스·장소를 관리하고 Link Service는 SNS 링크에서 장소 정보를 추출합니다. 제 작업은 주로 Core Service의 인증과 지도 공유 기능에 집중했습니다.

**기술 스택** · Java 17 · Spring Boot · Spring Security · JWT · PostgreSQL · Kakao Local API

## 로컬 실행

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

## 프로젝트 기록

UMC 2026 THE_LIMITS에서 mesh-letato 팀이 함께 개발한 백엔드의 개인 포트폴리오 사본입니다. 구현을 살펴보려면 기본 브랜치인 `develop`을 참고해 주세요. 팀의 기존 브랜치와 커밋 내역을 옮기면서 개인 이메일과 배포용 AWS 계정 번호를 가렸습니다. 이 과정에서 커밋 ID가 변경되었습니다.
