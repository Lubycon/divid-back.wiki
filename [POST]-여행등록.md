|메소드|경로|설명|
|------|---|---|
|POST|/trips|여행등록|

![스크린샷 2021-05-09 오후 11 28 30](https://user-images.githubusercontent.com/43192041/117576027-32d73800-b11f-11eb-97e9-ecbef685cd6b.png)

## Request Header
```
{
    "Content-Type": "application/json",
    "jwtAccessToken" : "testtesttest"
}
```
## Request Body
```
{
  "tripName": "테스트 여행2 여행중!!",
  "startDate": "2021-05-18",
  "endDate": "2021-05-25",
  "enterCode" : "77"
}
```
## Response
<Success> status : 200
```
{
    "message": "여행 생성 완료 되었습니다."
}
```