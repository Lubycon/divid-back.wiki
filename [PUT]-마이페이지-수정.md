|메소드|경로|설명|
|------|---|---|
|PUT|/users/mypage|마이페이지 수정|

![스크린샷 2021-05-19 오후 7 29 50](https://user-images.githubusercontent.com/43192041/118798427-965c2500-b8d8-11eb-855f-948436de61b3.png)

## Request Header
```
{
    "Content-Type": "application/json",
    "jwtAccessToken" : "고유 AccessToken"
}
```
## Request Body
```
{
    "nickName" : "TEST",
    "profileImg" : "ico_Bear"
}
```
## Response
<Success> status : 200
```
{
    "message": "회원 정보 수정이 완료 되었습니다."
}
```