|메소드|경로|설명|
|------|---|---|
|POST|/auth/login|회원가입|

<img width="321" alt="스크린샷 2021-05-09 오후 10 49 14" src="https://user-images.githubusercontent.com/43192041/117574606-f0126180-b118-11eb-9733-0eca8082408c.png">

## Request Header
```
{
    "Content-Type": "application/json",
    "accessToken" : "카카오에서 받은 accessToken" 
}
```
## Request Header
```
{
    "JwtAccessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWJqZWN0IjoibG9naW4iLfdafsfsaCJpZCI6NSwiaXNzdWVyIjoiU1lKX0lTU1VFIiwiZXhwIjoxNjIxOTQxNTc2fQ.Hl_Gg4t_drgduYF1h1nWWq09hG2Dn0LizqjmDpKaVT8",
    "JwtRefreshToken" : "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWJqZWN0IjoibG9naW4iLfdafsfdfasfdsafsdsaCJpZCI6NSwiaXNzdWVyIjoiU1lKX0lTU1VFIiwiZXhwIjoxNjIxOTQxNTc2fQ.Hl_Gg4t_drgduYF1h1nWWq09hG2Dn0LizqjmDpKaVT8" 
}
```
## Response
<Success> status : 200
```
{
    "kakaoId": 1720700000,
    "email": "test@naver.com",
    "name": "테스트",
    "profileImg": "cat"
}
```