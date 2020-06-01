## 달력 조회

| 메소드 | 경로        | 설명           |
| ------ | ----------- | -------------- |
| GET    | /diary/:uid | 메인 달력 조회 |



## Request Query

| key  | 설명    | 타입   | 비고     |
| ---- | ------- | ------ | -------- |
| uid  | 유저 id | String | NOT-NULL |



## Response

| key      | 설명          | 타입    | 비고              |
| -------- | ------------- | ------- | ----------------- |
| diary_date     | 작성 날짜     | String  | "mm-dd", NOT-NULL |
| diary_write    | 작성 여부     | Boolean | NOT-NULL          |
| icon_img | 아이콘 이미지 | String  | NOT-NULL          |

### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "달력 조회 성공",
    "data":[
        {
            "diary_date": "04-11",
            "diary_write": true,
            "icon_img": "https://user-images.githubusercontent.com/39720852/83339704-6f919100-a30b-11ea-963b-303a2bb13f66.png"
        },
        {
            "diary_date": "05-31",
            "diary_write": true,
            "icon_img": "https://user-images.githubusercontent.com/39720852/83339843-6bb23e80-a30c-11ea-88cd-c1e3c6497a5e.png"
        }
    ]
}
```

#### ㅤ

### < Fail >


- 입력값이 null value인 경우 

```json
{
    "status": 400,
    "success": false,
    "message": "파라미터 값이 잘못되었습니다"
}
```

### ㅤ

### ㅤ