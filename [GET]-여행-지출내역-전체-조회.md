|메소드|경로|설명|
|------|---|---|
|GET|/expenses/all?tripId={bee65b83-25bf-48a7-8f56-4a73a1aabf03}|여행 지출내역 전체 조회|

![스크린샷 2021-05-27 오후 9 37 28](https://user-images.githubusercontent.com/43192041/119827125-bd979f80-bf33-11eb-9c39-5db208c8bbdb.png)


## Request Header
```
{
    "Content-Type": "application/json",
    "JwtAccessToken" : "고유 AccessToken"
}
```
## Request Body

## Response
**Success** status : 200
```
[
    {
        "tripTotalPrice": 60000,
        "payDate": "2021-05-24",
        "detailResponses": []
    },
    {
        "tripTotalPrice": 60000,
        "payDate": "2021-05-23",
        "detailResponses": [
            {
                "expenseId": 6,
                "userId": 2,
                "profileImg": "ico_Bear",
                "nickName": "친구2",
                "totalPrice": 10000,
                "title": "네번쨰",
                "me": false
            }
        ]
    },
    {
        "tripTotalPrice": 60000,
        "payDate": "2021-05-22",
        "detailResponses": []
    },
    {
        "tripTotalPrice": 60000,
        "payDate": "2021-05-21",
        "detailResponses": [
            {
                "expenseId": 2,
                "userId": 2,
                "profileImg": "ico_Bear",
                "nickName": "친구2",
                "totalPrice": 10000,
                "title": "ㅁㅇㄹㄴㅁㄹㄴㅁㅇㄹ",
                "me": false
            },
            {
                "expenseId": 5,
                "userId": 2,
                "profileImg": "ico_Bear",
                "nickName": "친구2",
                "totalPrice": 10000,
                "title": "세번째",
                "me": false
            }
        ]
    },
    {
        "tripTotalPrice": 60000,
        "payDate": "2021-05-20",
        "detailResponses": [
            {
                "expenseId": 3,
                "userId": 2,
                "profileImg": "ico_Bear",
                "nickName": "친구2",
                "totalPrice": 10000,
                "title": "두번째",
                "me": false
            },
            {
                "expenseId": 4,
                "userId": 2,
                "profileImg": "ico_Bear",
                "nickName": "친구2",
                "totalPrice": 10000,
                "title": "세번째",
                "me": false
            }
        ]
    },
    {
        "tripTotalPrice": 60000,
        "payDate": "2021-05-19",
        "detailResponses": [
            {
                "expenseId": 7,
                "userId": 2,
                "profileImg": "ico_Bear",
                "nickName": "친구2",
                "totalPrice": 10000,
                "title": "다섯번째",
                "me": false
            }
        ]
    }
]
```