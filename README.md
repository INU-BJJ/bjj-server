![밥점줘 앱의 식당별 메뉴, 메뉴 랭킹, 사진 리뷰, 캐릭터 뽑기 화면](..%2F..%2F..%2FBJJ%2F%EB%B0%A5%EC%A0%90%EC%A4%98%20%ED%99%8D%EB%B3%B4%ED%8F%AC%EC%8A%A4%ED%84%B0.png)

# 밥점줘 | 인천대학교 학식 평점 커뮤니티

## 1. Project Overview

밥점줘는 인천대학교 학생들이 교내 식당의 오늘 메뉴를 한눈에 보고, 먼저 먹어 본 학생들의 평점과 사진 리뷰를 참고해 식사를 고르는 서비스입니다. 좋아하는 메뉴가 나오는 날에는 알림을 받고, 리뷰로 모은 포인트로 캐릭터 아이템을 뽑을 수 있습니다.

이 저장소는 밥점줘의 Spring Boot 백엔드입니다. 교내 식당의 주간 식단을 수집하고 모바일 앱에 식단·리뷰·메뉴 랭킹 API를 제공합니다.

## 2. Team Members

| [jiyunio](https://github.com/jiyunio) | [ImKEISS](https://github.com/ImKEISS) |
| :---: | :---: |
| [<img src="https://github.com/jiyunio.png?size=160" width="90" alt="jiyunio 프로필">](https://github.com/jiyunio) | [<img src="https://github.com/ImKEISS.png?size=160" width="90" alt="ImKEISS 프로필">](https://github.com/ImKEISS) |
| 백엔드 개발자 | 백엔드 개발자 |

## 3. System Architecture

하나의 Spring Boot 애플리케이션이 앱의 API 요청과 정기 작업을 함께 처리합니다. 앱에서 오늘의 메뉴를 열면 서버는 미리 수집해 MySQL에 저장한 식단을 조회합니다.

```mermaid
flowchart LR
    app["밥점줘 앱"] -->|HTTP 요청| api
    subgraph server["Spring Boot 서버"]
        api["Spring Security · Controller"] --> service["도메인 서비스"]
        service --> repo["Repository"]
        scheduler["스케줄러"] --> diet["주간 식단 갱신"]
        diet --> repo
        scheduler --> push["관심 메뉴 알림"]
        push --> repo
    end
    repo --> db[("MySQL")]
    diet -->|식단 수집 · Jsoup| inu["인천대학교 식단 페이지"]
    diet -->|메뉴 구조화 · Spring AI| gemini["Gemini API"]
    push --> fcm["Firebase Cloud Messaging"]
    fcm -->|푸시 알림| app
```

## 4. Project Structure

서버 코드는 기능별로 `domain` 아래에 모여 있습니다. 예를 들어 리뷰 API를 따라가려면 `review/controller`에서 요청 경로를 찾고, `review/service`에서 처리 규칙을, `review/repository`에서 데이터 접근 코드를 확인하면 됩니다.

```text
src/main/java/com/appcenter/BJJ/
├── domain/
│   ├── todaydiet/      식단 수집·갱신, 식당별 오늘의 메뉴 조회
│   ├── menu/           메뉴 좋아요와 학기별 랭킹
│   ├── review/         리뷰 작성·조회, 공감과 신고
│   ├── member/         소셜 로그인, 회원 프로필과 알림 설정
│   ├── notification/   기기 토큰 등록과 식단 푸시 알림
│   ├── item/           아이템 뽑기와 착용
│   ├── event/          웰컴 포인트 이벤트
│   ├── banner/         배너 관리와 조회
│   ├── image/          이미지 제공
│   └── web/            서비스 이용약관과 개인정보 처리방침
└── global/
    ├── config/         보안과 외부 서비스 등 공통 설정
    ├── exception/      예외 처리와 오류 응답
    ├── jwt/            JWT 인증 처리
    └── util/           공통 유틸리티
```
