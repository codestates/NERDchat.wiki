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

## 4. Commit
   * [Server/Client] / body
   > ex) [Client] Fix: App.css Style

## 5. Task Card
   * [Server/Client] / Title
 > ex ) [Server] Add: SignUp
```
> ### ISSUE
> * Group:  `client`, `server`, `sr`
> * Type: `bug`, `feature`, `delete`
> * Detail: fix actions from client redux
> 
> ### TODO
> 1. [ ]  Job1
> 2. [ ]  Job2
> 3. [ ]  Job3
> 
> ### Estimated time
> > Pick one
> 
> ### `0.5h`
> ### `1h`
> ### `1.5h`
> ### `2h`
> ### `2.5h`
> ### `3h`
> ### Labels
> * Estimated time: `E: 1h`
> * Group : `client`, `server`
> * Sprint: `Sprint__NUMBER__`
> * Urgency: `High`, `Middle`, `Low`

```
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
|client-dev|client dev|client에 병합|
|server|server|server 기본 브랜치|
|server-dev|server dev|server에 병합|
|feature|feature/branch-name|dev에 병합|

## 9. Lint 규칙
> * semistandard를 따른다.

## 10. Node Version
     v14.17.5