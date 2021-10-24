RestAPI 의 동작여부와 버전, 다국어 지원 확인을 위한 기본 API

**API version** : 2021-10-24
2021-10-24
* 최초 등록

## Request
|Method|URI|
|:---:|---|
|GET|https://IP/v1|

**URI Parameters**
|Name|Type|Description|
|:---:|---|---|

**Request Body (POST 등의 추가 자료)**
|Name|Type|필수(기본값)|Description|
|---|---|:---:|---|

**Security (사용안함)**
|Key|Value|Description|
|:---:|---|---|
|Authorization|Bearer **JWT**|서비스 토큰|

## Response
|Name|Type|Description|
|:---:|---|---|
|code|int|실행결과에 따른 코드|
|msg|string|code의 상세정보|
|ver|string|API 버전|

**code 표**
|HTTP status code|HTTP status 메시지|code|Description|
|:---:|---|:---:|---|
|200|OK|0|성공|
|400|Bad Request|1|요청 파라미터 오류|
|401|Unauthorized|1|서비스 토큰이나 로그인등 권한 확인 필요|
|403|Forbidden|1|접근 권한 오류|
|403|Forbidden|2|사용 권한 오류|
|500|Internal Server Error|1|예외 발생|

## Examples
**Request**
> GET v1/labels<br/>
> Content-Type: application/json; charset=utf-8

**Response**
> {<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;"code":0,<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;"msg":"Hi, pershendetje, ሃይ, مرحبا, Ողջու՜յն, прывітанне, ওহে, здравей, 你好, გამარჯობა, היי, नमस्ते, hæ, こんにちは, ನಮಸ್ತೆ, сәлем, សួស្តី, 안녕, ສະບາຍດີ, здраво, ഹായ്, हाय, ဟိုင်း, नमस्ते سلام, cześć, ਹਾਇ, හායි, živjo, வணக்கம், హాయ్, สวัสดี, Привіт, ہیلو, Chào",<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;"ver":"1.0.1"<br/>
> }
