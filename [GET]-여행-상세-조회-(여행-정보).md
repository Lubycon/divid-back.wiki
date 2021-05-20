|메소드|경로|설명|
|------|---|---|
|GET|/trips?tripId={f903a3e4-fe30-4d7c-b674-5034f6886d60}|여행 상세 조회|

![스크린샷 2021-05-19 오후 7 42 10](https://user-images.githubusercontent.com/43192041/118799944-4ed69880-b8da-11eb-984b-b60365e9ad3c.png)
![스크린샷 2021-05-19 오후 7 41 37](https://user-images.githubusercontent.com/43192041/118799886-3cf4f580-b8da-11eb-88d4-490abed0d356.png)
## Request Header
```
{
    "Content-Type": "application/json",
    "jwtAccessToken" : "testtesttest"
}
```
## Request Params
```
{
  "tripId": "f903a3e4-fe30-4d7c-b674-5034f6886d60"
}
```
## Response
**SUCCESS** status : 200
로그인 유저(me :true) 가장 먼저
```
{
    "tripId": "9d2a650f-1528-4e2a-8c50-331e8f959362",
    "tripName": "여행 테스트",
    "inviteCode": "75",
    "startDate": "2021-05-18",
    "endDate": "2021-05-19",
    "userInfoResponseList": [
        {
            "userId": 2,
            "nickName": "test",
            "profile": "ico_Bear",
            "me": true
        },
        {
            "userId": 1,
            "nickName": "test2",
            "profile": "ico_Rabbit",
            "me": false
        }
    ]
}
```
**FAIL** status : 400
```
{
    "message": "Entity Not Found"
}
```
**FAIL** status : 403  
- inviteCode 틀렸을 시
- 멤버가 아닐 시
```
{
    "message": "Access is Denied"
}
```