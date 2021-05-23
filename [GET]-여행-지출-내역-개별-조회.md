|메소드|경로|설명|
|------|---|---|
|GET|/expenses?tripId={tripId}&expenseId={expenseId}|여행 지출내역 개별 조회|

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