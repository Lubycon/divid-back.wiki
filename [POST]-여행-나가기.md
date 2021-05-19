|메소드|경로|설명|
|------|---|---|
|POST|/trips/exit?tripId={7c03e835-7a94-40bc-8276-75713e169824}|여행 정보 조회|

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
**SUCCESS** status : 200
```
{
    "message": "여행 나가기 완료 되었습니다."
}
```
