## 작성 일기 등록

| 메소드 | 경로            | 설명               |
| ------ | --------------- | ------------------ |
| POST   | /diary/register | 작성 일기 등록하기 |



## Request Body

```json
{
  "uid": "uid",
  "diary_title": "양식 먹은 날",
  "icon_category": "양식",
  "diary_content": "양식이 최고야"
}
```

* uid : 사용자 아이디
* diary_title: 일기 제목
* icon_category: 아이콘 카테고리
* diary_content: 일기 내용



## Response

### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "일기 등록 성공"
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