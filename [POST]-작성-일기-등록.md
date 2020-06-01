## 작성 일기 등록

| 메소드 | 경로            | 설명               |
| ------ | --------------- | ------------------ |
| POST   | /diary/register | 작성 일기 등록하기 |



## Request Body

```json
{
  "uid": "uid",
  "diary_title": "푸들이랑 리조또 옴뇸뇸",
  "icon_category": "양식",
  "diary_content": "푸들도 리조또도 최고야"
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
    "message": "필요한 값이 없습니다"
}
```

### ㅤ

### ㅤ