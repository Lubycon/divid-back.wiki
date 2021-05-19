|메소드|경로|설명|
|------|---|---|
|GET|/users/login|회원가입|

<img width="321" alt="스크린샷 2021-05-09 오후 10 49 14" src="https://user-images.githubusercontent.com/43192041/117574606-f0126180-b118-11eb-9733-0eca8082408c.png">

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