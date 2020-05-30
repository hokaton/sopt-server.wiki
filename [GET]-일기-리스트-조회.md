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
            "diary_title": "제목1",
            "diary_content": "내용1",
            "icon_img": "https://images.unsplash.com/photo-1503249023995-51b0f3778ccf?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=60"
        },
        {
            "diary_title": "제목2",
            "diary_content": "내용2",
            "icon_img": "https://images.unsplash.com/photo-1503249023995-51b0f3778ccf?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=60"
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
    "message": "입력값에 null value"
}
```

### ㅤ

### ㅤ