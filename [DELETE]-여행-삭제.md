|메소드|경로|설명|
|------|---|---|
|DELETE|/trips?tripId={09ff558e-64ea-4af7-853a-24e65c6ca3e0}|여행 삭제|

![스크린샷 2021-05-19 오후 7 36 42](https://user-images.githubusercontent.com/43192041/118799327-8d1f8800-b8d9-11eb-8818-39c9378e4cb9.png)

## Request Header
```
{
    "Content-Type": "application/json",
    "jwtAccessToken" : "고유 AccessToken"
}
```
## Request Body

## Response
<Success> status : 200
```
{
    "message": "여행 삭제 완료 되었습니다."
}
```