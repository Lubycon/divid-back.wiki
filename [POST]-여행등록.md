|메소드|경로|설명|
|------|---|---|
|POST|/trips|여행등록|

![스크린샷 2021-05-09 오후 11 16 21](https://user-images.githubusercontent.com/43192041/117575408-9449d780-b11c-11eb-8dd3-7a588b78ed24.png)

## Request Header
```
{
    "Content-Type": "application/json",
}
```
## Request Body
```
{
  "endDate": "2021-05-13",
  "ownerId": 0,
  "startDate": "2021-05-14",
  "tripNm": "TEST TRIP"
}
```
## Response
<Success> status : 200
```
{
    "message": "여행 저장 성공"
}
```