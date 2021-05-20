|메소드|경로|설명|
|------|---|---|
|GET|/trips/all|여행 리스트 조회|

![스크린샷 2021-05-19 오후 7 36 42](https://user-images.githubusercontent.com/43192041/118799327-8d1f8800-b8d9-11eb-8818-39c9378e4cb9.png)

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
[
    {
        "tripId": "244ba584-099d-4eb3-954e-0766132ac9e1",
        "tripName": "테스트 여행2 여행중!!",
        "startDate": "2021-05-18",
        "endDate": "2021-05-25",
        "end": false,
        "memberCnt": 2,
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
]
```