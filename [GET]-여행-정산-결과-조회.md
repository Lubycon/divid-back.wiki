|메소드|경로|설명|
|------|---|---|
|GET|/expenses/calculate/summary?tripId={fbc0408a-1958-4dc3-99f4-a2aaf41daf40}|여행 정산 결과 조회|

<img width="181" alt="스크린샷 2021-06-14 오전 12 36 35" src="https://user-images.githubusercontent.com/43192041/121813783-95849c00-cca8-11eb-8385-476cb5a550a4.png">

## Request Header
```
{
    "Content-Type": "application/json",
    "accessToken" : "고유 AccessToken"
}
```
## Request Body

## Response
**Success** status : 200
```
{
    "nickName": "ㅅㅇㅈ",
    "detailList": [
        {
            "profileImg": "ico_Bear",
            "nickName": "친구5",
            "userId": 5,
            "payerId": 0,
            "price": -1000,
            "type": "TAKE"
        },
        {
            "profileImg": "ico_Bear",
            "nickName": "친구2",
            "userId": 5,
            "payerId": 0,
            "price": -7500,
            "type": "TAKE"
        }
    ]
}
```

type
- GIVE : 줘야할 돈
- TAKE : 받아야 할 돈
- NO : 내가 쓴거라 주고 받을 필요가 없는 돈