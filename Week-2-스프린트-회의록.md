# week 2 스프린트 회의록

# 결정 사항

-   js package 관리는 yarn을 사용합니다.
-   매주 스프린트 회의에서 결정된 구현목록은 각 주의 마일스톤에 정리합니다.
-   fe의 main, guest, host는 각각 독립적인 react app으로 분리합니다.
-   각 스프린트별 구현에 github 이슈 번호를 기입합니다.
-   깃허브에 이미 생성된 이슈가

# 데모 시나리오

-   1. index page 들어간다
-   2. 코드를 치고 guest 로 이동한다
-   3. guest app에서 서버로 데이터를 요청한다
-   4. 서버는 db에 요청하고 DB 더미테이터를 가져온 뒤, 클라이언트로 전송한다
-   5. 전송받은 데이터를 react app에 뿌린다.

# 기능 구현 및 할일 목록

-   제목 형식
    -   기능 구현 - 작업 예상 기간 - 담당

## env setting - day1 - 공동

-   0. 폴더 구조 설계
-   1. eslint - naver
-   2. prettier
-   3. babel
-   4. dot env 설정
-   5. nodemon
-   6. package.json script
-   7. jest 설정

## ci/cd - day 1 ~ 2 - 김유준

-   우선순위 : 0순위

-   클라우드에 배포되는것이 가장 최우선
-   react app index page 가 나올 수 있도록 설정
-   도커 구성은 임시
-   자동 빌드 fe를 자동으로 번들링 되어야함
-   be 코드를 바벨링되어야함
-   바벨 빌드된 폴더에 번들링된 fe 코드들이 들어가져야함
-   서버 설정 - 도커 로컬 / 리모트 정책

## DB 설계 - day 1 ~ 3 - 권혁, 김근영/ 홍태의

-   우선순위 : 0순위

## DB model 구현 - day 1 ~ 3 - 미정

-   우선순위 : 1순위

## DB model의 개발용 더미 데이터 - day 1 ~ 3 - 미정

-   우선순위 : 2순위

## DB model 테스트 코드 - day 1 ~ 3 - 미정

-   우선순위 : 3순위

## 2. graphql 서버 설정 - day 4 - 미정

-   우선순위 : 4순위

*   클라우드 올리기만함
*   간단한 세팅
*   배포 가능하도록 만듬

## 3. express server - day 2 ~ day 4 - 미정

-   우선순위 : 2
-   app 별 라우팅
-   더미 api 라우팅

## main page react app setting - day1 - 미정

-   우선순위 : 1
-   1. cra 및 빌드 확인

## main page react app routing 구현 - day 1 ~ day 4 - 미정

-   우선순위 : 1
-   이벤트 코드 입력시 guest app 으로 페이지 이동함

## guest page react app setting - 미정

-   우선순위 : 1
-   1. cra 및 빌드 확인 - day1

## guest react app 질문 카드 컴포넌트 - 미정

-   우선순위 : 2
-   2. data fetch하는정도, 질문 더미데이터를 보여줌 - day 3 ~ 4
-   3. 질문 카드 컴포넌트 - day 3 ~ 4

## guest react app 적당한 css styling - 미정

-   우선순위 : 3
-   4. 적당한 스타일링 - day4

## host react app setting - 미정

-   우선순위 : 1
-   1. cra 및 빌드 확인 - day1
