|메소드|경로|설명|
|------|---|---|
|POST|/users/withdrawal|회원 탈퇴|

![스크린샷 2021-05-19 오후 7 29 50](https://user-images.githubusercontent.com/43192041/118798427-965c2500-b8d8-11eb-855f-948436de61b3.png)
![스크린샷 2021-05-19 오후 7 33 43](https://user-images.githubusercontent.com/43192041/118798912-226e4c80-b8d9-11eb-94b7-723aef5fbd51.png)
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
    "message": "회원 탈퇴 완료 되었습니다."
}
```
