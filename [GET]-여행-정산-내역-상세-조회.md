|메소드|경로|설명|
|------|---|---|
|GET|/expenses/calculate/all?tripId={fbc0408a-1958-4dc3-99f4-a2aaf41daf40}|여행 정산 내역 상세 조회|

<img width="218" alt="스크린샷 2021-06-13 오후 4 51 33" src="https://user-images.githubusercontent.com/43192041/121799526-9fd27600-cc67-11eb-9bcf-b1af999516fe.png">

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
[
    {
        "payDate": "2021-05-20",
        "calculateListDetails": [
            {
                "id": 1,
                "payDate": null,
                "totalPrice": 25000,
                "title": "치킨 테스트",
                "profileImg": "ico_Bear",
                "nickName": "친구5",
                "me": false,
                "calculateListDetails": [
                    {
                        "profileImg": "bear",
                        "nickName": "ㅅㅇㅈ",
                        "userId": 5,
                        "payerId": 1,
                        "price": 5000,
                        "type": "GIVE"
                    },
                    {
                        "profileImg": "ico_Bear",
                        "nickName": "친구3",
                        "userId": 3,
                        "payerId": 1,
                        "price": 5000,
                        "type": "NO"
                    }
                ]
            }
        ]
    },
    {
        "payDate": "2021-05-19",
        "calculateListDetails": [
            {
                "id": 1,
                "payDate": null,
                "totalPrice": 10000,
                "title": "first",
                "profileImg": "ico_Bear",
                "nickName": "친구5",
                "me": false,
                "calculateListDetails": [
                    {
                        "profileImg": "bear",
                        "nickName": "ㅅㅇㅈ",
                        "userId": 5,
                        "payerId": 1,
                        "price": 5500,
                        "type": "GIVE"
                    },
                    {
                        "profileImg": "ico_Bear",
                        "nickName": "친구2",
                        "userId": 2,
                        "payerId": 1,
                        "price": 2500,
                        "type": "NO"
                    },
                    {
                        "profileImg": "ico_Bear",
                        "nickName": "친구5",
                        "userId": 1,
                        "payerId": 5,
                        "price": 15000,
                        "type": "TAKE"
                    },
                    {
                        "profileImg": "ico_Bear",
                        "nickName": "친구2",
                        "userId": 2,
                        "payerId": 5,
                        "price": 5000,
                        "type": "TAKE"
                    }
                ]
            },
            {
                "id": 5,
                "payDate": null,
                "totalPrice": 20000,
                "title": "햄버거 테스트",
                "profileImg": "bear",
                "nickName": "ㅅㅇㅈ",
                "me": true,
                "calculateListDetails": [
                    {
                        "profileImg": "bear",
                        "nickName": "ㅅㅇㅈ",
                        "userId": 5,
                        "payerId": 1,
                        "price": 5500,
                        "type": "GIVE"
                    },
                    {
                        "profileImg": "ico_Bear",
                        "nickName": "친구2",
                        "userId": 2,
                        "payerId": 1,
                        "price": 2500,
                        "type": "NO"
                    },
                    {
                        "profileImg": "ico_Bear",
                        "nickName": "친구5",
                        "userId": 1,
                        "payerId": 5,
                        "price": 15000,
                        "type": "TAKE"
                    },
                    {
                        "profileImg": "ico_Bear",
                        "nickName": "친구2",
                        "userId": 2,
                        "payerId": 5,
                        "price": 5000,
                        "type": "TAKE"
                    }
                ]
            }
        ]
    },
    {
        "payDate": "2021-05-17",
        "calculateListDetails": [
            {
                "id": 1,
                "payDate": null,
                "totalPrice": 10000,
                "title": "first",
                "profileImg": "ico_Bear",
                "nickName": "친구5",
                "me": false,
                "calculateListDetails": [
                    {
                        "profileImg": "bear",
                        "nickName": "ㅅㅇㅈ",
                        "userId": 5,
                        "payerId": 1,
                        "price": 5500,
                        "type": "GIVE"
                    },
                    {
                        "profileImg": "ico_Bear",
                        "nickName": "친구2",
                        "userId": 2,
                        "payerId": 1,
                        "price": 2500,
                        "type": "NO"
                    }
                ]
            }
        ]
    }
]
```

type
- GIVE : 줘야할 돈
- TAKE : 받아야 할 돈
- NO : 내가 쓴거라 주고 받을 필요가 없는 돈