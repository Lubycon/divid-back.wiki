|메소드|경로|설명|
|------|---|---|
|DELETE|/expenses?tripId={3b2a9664-ecb3-4123-8f90-c144fe12497b}&expenseId={2}|여행 지출 내역 삭제|

<img width="242" alt="스크린샷 2021-05-23 오전 11 22 05" src="https://user-images.githubusercontent.com/43192041/119246059-1e804a00-bbb9-11eb-88c2-f26e3276b18a.png">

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
    "message": "여행 내역 삭제 완료 되었습니다."
}
```