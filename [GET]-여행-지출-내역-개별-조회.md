|메소드|경로|설명|
|------|---|---|
|GET|/expenses?tripId={tripId}&expenseId={expenseId}|여행 지출내역 개별 조회|

<img width="278" alt="스크린샷 2021-05-23 오후 10 21 26" src="https://user-images.githubusercontent.com/43192041/119262165-384f7a80-bc15-11eb-9945-84883329b456.png">

## Request Header
```
{
    "Content-Type": "application/json",
    "jwtAccessToken" : "고유 AccessToken"
}
```
## Request Body

## Response
**Success** status : 200
```
{
    "expenseId": 1,
    "payDate": "2021-05-15",
    "totalPrice": 20000,
    "title": "테스트 입력",
    "payerId": 1,
    "profileImg": "ico_Bear",
    "nickName": "ㅅㅇㅈ",
    "individual": false,
    "getExpenseDetails": [
        {
            "userId": 3,
            "nickName": "친구3",
            "profileImg": "ico_Rabbit",
            "me": false,
            "price": 10000
        },
        {
            "userId": 2,
            "nickName": "친구2",
            "profileImg": "ico_Bear",
            "me": false,
            "price": 10000
        }
    ]
}
```