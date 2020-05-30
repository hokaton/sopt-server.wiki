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
            "icon_img": "https://images.unsplash.com/photo-1503249023995-51b0f3778ccf?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=60"
        },
        {
            "diary_date": "05-31",
            "diary_write": true,
            "icon_img": "https://images.unsplash.com/photo-1503249023995-51b0f3778ccf?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=60"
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
    "message": "입력값에 null value"
}
```

### ㅤ

### ㅤ