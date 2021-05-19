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
        "tripId": "fe1ba18a-ee08-4212-993c-eaab18dc0ac0",
        "tripName": "테스트 여행1",
        "startDate": "2021-05-14",
        "endDate": "2021-05-16",
        "end": true,
        "memberCnt": 1
    },
    {
        "tripId": "f26b3068-a097-438f-afe5-380add5b7c7c",
        "tripName": "테스트 여행2 여행중!!",
        "startDate": "2021-05-18",
        "endDate": "2021-05-25",
        "end": false,
        "memberCnt": 1
    }
]
```