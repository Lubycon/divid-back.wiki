|메소드|경로|설명|
|------|---|---|
|GET|/expenses?tripId={tripId}&expenseId={expenseId}|여행 지출 내역 수정|

<img width="294" alt="스크린샷 2021-05-23 오전 11 17 22" src="https://user-images.githubusercontent.com/43192041/119245966-75d1ea80-bbb8-11eb-86ce-bb8a05e0a2e3.png">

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
    "tripId" : "28d0fdd3-e24a-4b3c-92ba-bebc6ce57aa0",
    "payDate" : "2021-05-15",
    "totalPrice" : 15000,
    "title" : "2222",
    "payerId" : 1,
    "individual" : true,
    "expenseDetails" :  [
            {
                "userId": 5,
                "nickName": "친구5",
                "profileImg": "ico_Bear",
                "me": true,
                "price" : 5000
            },
            {
                "userId": 3,
                "nickName": "친구2",
                "profileImg": "ico_Rabbit",
                "me": false,
                "price" : 5000
            },
            {
                "userId": 4,
                "nickName": "친구3",
                "profileImg": "ttt",
                "me": false,
                "price" : 5000
            }
            ,
            {
                "userId": 6,
                "nickName": "ㅅㅇㅈ",
                "profileImg": "ico_Monkey",
                "me": false,
                "price" : 5000
            }
        ]
}
```
## Response
**Success** status : 200
```
{
    "message": "여행 내역 수정 완료 되었습니다."
}
```