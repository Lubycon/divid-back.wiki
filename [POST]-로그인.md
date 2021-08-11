|메소드|경로|설명|
|------|---|---|
|POST|/kakaoLogin|카카오 로그인|

## Request Header
```
{
    "Content-Type": "application/json",
    "kakaoAccessToken" : "고유 accessToken" 
}
```
## Request Body

## Response
<Success> status : 200


|메소드|경로|설명|
|------|---|---|
|POST|/googleLogin|구글 로그인|

## Request Body
```
{
    "loginId": ~~,
    "email": ~~,
    "name": ~~
}
```
## Response
<Success> status : 200


