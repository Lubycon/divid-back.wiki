|메소드|경로|설명|
|------|---|---|
|GET|/users/mypage|마이페이지 조회|

![스크린샷 2021-05-19 오후 7 29 50](https://user-images.githubusercontent.com/43192041/118798427-965c2500-b8d8-11eb-855f-948436de61b3.png)

## Request Header
```
{
    "Content-Type": "application/json",
    "JwtAccessToken" : "고유 accessToken" 
}
```
## Request Body

## Response
<Success> status : 200
```
{
    "nickName": "신유진",
    "profile" : "ico_Bear" 
}
```