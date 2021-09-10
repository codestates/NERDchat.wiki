# Team Rule

## 1. 생활 규칙
   * AM 9:30 : 회의 시작 및 해야 할 일들 이슈에 작성 ( 지각시 지각비 10000원 )
   * PM 12:00 ~ PM 1:00  점심시간 🍽
   * PM 3:30 ~ PM 4:00  휴식 시간
   * PM 5:00 ~ PM 6:00  코드 리뷰 및 회고
   * PM 6:00 ~ PM 7:00  저녁시간 🍽
   * AM 2:00 이후로는 코딩 하지 않기 ❎
   * 하루에 30 분 이상의 산책 1 회 이상 하기 (원하면 디스코드에 인증 사진 올리기) 🌲🏃‍♂️
   * 모은 지각비로 프로젝트 이후, 즐거운 회식하기 😁
   * 일주일에 하루 정해서 코딩 하지 않고 쉬기 (인증 필수)

## 2. 상호존중 규칙
   * 욕하지 않기 ❌
   * 원하는 대로 되지 않거나 의견이 다르다고 해서 화부터 내지 않기 😠
   * 의견이 다른 경우, 제비뽑기 하기 (다수결, 팀장님의 결정 등등) 🤝
   * 새벽 2시 이후 메시지 금지 😢


## 3. PR 형식
   * [Server/Client] / body (#v)
   > ex) [Server] / Add: Login (#1)

   > ```
   > ### PR 타입(하나 이상의 PR 타입을 선택해주세요)
   > -[] 기능 추가
   > -[] 기능 삭제
   > -[] 버그 수정
   > -[] 의존성, 환경 변수, 빌드 관련 코드 업데이트
   > 
   > ### 반영 브랜치
   > ex) feat/login -> dev
   > 
   > ### 변경 사항
   > ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.
   > 
   > ### 테스트 결과
   > ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다. 결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플API를 첨부할 수도 있습니다.
   > 
   > ```

## 4. Commit
   * [Server/Client] / body
   > ex) [Client] Fix: App.css Style

## 5. Task Card
   * [Server/Client] / Title
   > ex) [Server] 게임 카테고리 리스트 api
   > * Label: BareMinimum Difficulty: ★ E: 1 Server

## 6. 변수 이름 - Camel-case
> * clientLogin

## 7. 컴포넌트 이름 - Pascal-case
> * Card.js
> * Card.css

## 8. 브랜치 규칙

|종류|사용 패턴|특징|
|------|---|---|
|master|master|가장 최신으로 배포된 버전|
|client|client|client 기본 브랜치|
|server|server|server 기본 브랜치|
|feature|feature/branch-name|client, server에 병합|

## 9. Lint 규칙
> * semistandard를 따른다.

## 10. Node Version
     v14.17.5