|메소드|경로|설명|
|------|---|---|
|POST|/expenses |여행 지출내역 입력|

<img width="263" alt="스크린샷 2021-05-23 오전 11 20 37" src="https://user-images.githubusercontent.com/43192041/119246040-ea0c8e00-bbb8-11eb-8b89-d72a1d95c847.png">

## Request Header
```
{
    "Content-Type": "application/json",
    "jwtAccessToken" : "testtesttest"
}
```
## Request Body
```
{
    "tripId" : "fbb09443-7c85-47c4-807d-35ab6f4d23c3",
    "payDate" : "2021-05-15",
    "totalPrice" : 14000,
    "title" : "테스트 내역",
    "payerId" : 1,
    "individual" : true,
    "expenseDetails" :  [
            {
                "userId": 3,
                "nickName": "친구3",
                "profileImg": "ico_Bear",
                "me": true,
                "price" : 10000
            },
            {
                "userId": 2,
                "nickName": "친구2",
                "profileImg": "ico_Rabbit",
                "me": false,
                "price" : 4000
            }
        ]
}
```
## Response
**Success** status : 200
```
{
    "message": "여행 내역 생성 완료 되었습니다."
}
```