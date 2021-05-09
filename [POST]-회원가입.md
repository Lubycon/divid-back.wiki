|메소드|경로|설명|
|------|---|---|
|POST|/users/login|회원가입|

![스크린샷 2021-05-09 오후 11 16 21](https://user-images.githubusercontent.com/43192041/117575408-9449d780-b11c-11eb-8dd3-7a588b78ed24.png)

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
  "email": "test@naver.com",
  "kakaoId": 12345677,
  "name": "테스트",
  "profileImg": "cat"
}
```
## Response
<Success> status : 200
```
{
    "message" : "회원가입 완료 되었습니다."
}
```