<div align="center">

# PINMOA BACKEND

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.0-6DB33F?logo=springboot&logoColor=white)

**UMC 2026 THE_LIMITS Hackathon** · Team mesh-letato

릴스에서 발견한 장소를 친구들과 한 지도에 모으는 앱<br />
**핀모아(PinMoa)의 백엔드 서버입니다.**

[ERD](./docs/erd.md) · [API 응답 형식](./docs/common-response-structure.md) · [로컬 실행](./docs/local-setup.md)

</div>

## ✨ PinMoa

- 인스타그램 릴스 링크에서 장소 정보 추출
- 친구들과 함께 쓰는 지도(스페이스) 생성 및 초대
- 카카오맵 장소 검색 및 스페이스별 저장
- 저장한 장소에 리뷰 작성

## 🛠️ 기술 스택

- **Backend** · Java 17, Spring Boot, Spring Security, Spring Data JPA
- **Database** · PostgreSQL, H2
- **API** · Kakao Local, Gemini

## 👩‍💻 담당 기능 · [Subin Kim](https://github.com/SubinKim311)

- [회원 관리 및 인증](./core-service/src/main/java/com/pinmoa/core/user/service/UserService.java) — 이메일 회원가입, JWT 로그인 및 토큰 재발급
- [스페이스 참여](./core-service/src/main/java/com/pinmoa/core/space/service/SpaceService.java#L121-L139) — 초대 코드 검증 및 중복 참여 방지
- [장소 검색 및 저장](./core-service/src/main/java/com/pinmoa/core/place/service/PlaceService.java) — 카카오 로컬 API 연동, 여러 스페이스에 동시 저장 및 중복 확인
