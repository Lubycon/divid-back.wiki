|메소드|경로|설명|
|------|---|---|
|GET|/trips/members?tripId={tripId}|여행 멤버 조회|

<img width="241" alt="스크린샷 2021-05-23 오후 10 16 05" src="https://user-images.githubusercontent.com/43192041/119261946-78622d80-bc14-11eb-931e-bd42a7d66a18.png">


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
    "tripId": "7821ccc4-270f-45a3-b22a-cd8b12a54b11",
    "tripName": "진행중 여행",
    "inviteCode": "77",
    "startDate": "2021-05-19",
    "endDate": "2021-07-19",
    "userInfoResponseList": [
        {
            "userId": 6,
            "nickName": "친구1",
            "profileImg": "ico_Bear",
            "me": true
        },
        {
            "userId": 7,
            "nickName": "친구2",
            "profileImg": "ico_Rabbit",
            "me": false
        }
    ]
}
```