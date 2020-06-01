### 일기 리스트 조회

| 메소드 | 경로        | 설명        |
| ------ | ----------- | ----------- |
| GET    | /diary/list/:uid | 일기 리스트 |



## Request Query

| key  | 설명    | 타입   | 비고     |
| ---- | ------- | ------ | -------- |
| uid  | 유저 id | String | NOT-NULL |



## Response

| key         | 설명          | 타입    | 비고              |
| ----------- | ------------- | ------- | ----------------- |
| diary_title  | 일기 제목     | String  | NOT-NULL |
| diary_content | 일기 내용     | String  | NOT-NULL          |
| icon_img    | 아이콘 이미지 | String  | NOT-NULL          |

### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "일기 리스트 조회 성공",
    "data":[
        {
            "diary_title": "학교앞 떡볶이집",
            "diary_content": "벤또는 언제나 맛있다. 너무 맛있어서 눈물이 난다....",
            "icon_img": "https://user-images.githubusercontent.com/39720852/83339898-1dea0600-a30d-11ea-8d19-a0d9f8a86b50.png"
        },
        {
            "diary_title": "순대국밥 먹은날",
            "diary_content": "우리집 아파트 아래 순대국밥은 진짜 존맛탱이다....",
            "icon_img": "https://user-images.githubusercontent.com/39720852/83339887-03179180-a30d-11ea-9544-f523a4d311b4.png"
        }
    ]
}
```

#### ㅤ

### < Fail >


- uid가 올바르지 않은 경우 

```json
{
    "status": 400,
    "success": false,
    "message": "파라미터 값이 잘못되었습니다"
}
```

### ㅤ

### ㅤ