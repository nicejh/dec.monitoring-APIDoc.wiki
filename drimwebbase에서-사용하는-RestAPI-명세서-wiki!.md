## 명명규칙 (Naming Convention)
1. [낙타표기법(camelCase)](https://zetawiki.com/wiki/%EC%B9%B4%EB%A9%9C%ED%91%9C%EA%B8%B0%EB%B2%95_camelCase,_%ED%8C%8C%EC%8A%A4%EC%B9%BC%ED%91%9C%EA%B8%B0%EB%B2%95_PascalCase)<br/>
API 및 변수명은 낙타표기법(camelCase) 을 표준으로 한다

2. [CRUD(Create Read Update Delete) 표기법](https://meetup.toast.com/posts/92)<br/>
URL 의 동작 구분은 RestAPI 기반의 CRUD(Create Read Update Delete) 표기법을 표준으로 한다<br/>
예외적으로 "요청 데이터를 포함한 Read(GET) 방식"은 XMLHttpRequest Level 1 의 GET 제약에 따라 POST 방식을 사용한다

3. 자료형 종류

|Type|Description|
|---|---|
|int|8바이트 기반 (long 형식을 포함한) 숫자형|
|string|문자열 (character 포함)|
|object|객체를 표현 (JSON Object)|
|array|1개이상의 객체 배열 (JSON Array)|
|time|locale 시간차에 대한 문제를 해결하기 위한 시간 표현<br>Unix Timestamp (표준시기반 1970년 1월 1일 0시 이후 경과초)<br>milli second 를 기본 단위로 함(JAVA 에서 사용하는 시간 기본단위)<br>https://www.epochconverter.com/ 를 통해 second 기반 확인|