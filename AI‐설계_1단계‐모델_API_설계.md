[구글 독스 API 명세](https://docs.google.com/spreadsheets/d/1F32ADK1x6Ey-Ht-vKNqrSAuR5tmRZYKyhWTxhGtHeUE/edit?gid=1657780482#gid=1657780482)

# 0. 닉네임 랜덤생성 (v1 구현예정)
**Endpoint:** `POST /generation/nickname`
<img width="457" alt="image" src="https://github.com/user-attachments/assets/75a3da79-27f5-446d-b8a2-efb1aef8107b" />

#### 요청 예시
```json
{
  "content": "가나디"
}
```

- **필수**
  - (없음)
- **선택**
  - `content`: string *(컨텍스트 정보용)*

#### 응답 예시

**200 OK**
```json
{
  "message": "닉네임이 생성되었습니다.",
  "data": {
    "nickname": "맛집 탐방하는펭귄61"
  }
}
```
<img width="1396" alt="image" src="https://github.com/user-attachments/assets/9d0819a6-593b-4479-b841-f9d526afb4ac" />


**400 Bad Request**
```json
{
  "message": "유효하지 않은 요청입니다.",
  "data": null
}
```

**500 Internal Server Error**
```json
{
  "message": "서버에서 오류가 발생했습니다. 잠시 후 다시 시도해주세요.",
  "data": null
}
```

# 1. 상품 상세 설명 생성 (v1 구현예정)
**Endpoint:** `POST /generation/description`

<img width="817" alt="image" src="https://github.com/user-attachments/assets/962629c2-7e44-47da-9db7-ffe232b0508b" />


#### 요청 예시
```json
{
  "url": "https://myprotein/link"
}
```

- **필수**
  - `url`: string
- **선택**
  - (없음)

#### 응답 예시

**200 OK**
```json
{
  "message": "상품 상세 설명이 생성되었습니다.",
  "data": {
    "description": "마이프로틴은 어쩌고 저쩌고 아주 훌륭한 상품입니다. 장점: 1. 맛있음, 2. 경제적임, 3. 배달비 무료(공구 한정)"
  }
}
```
<img width="1408" alt="image" src="https://github.com/user-attachments/assets/76243b60-fcd0-4291-88d5-3b3587b1147b" />


**400 Bad Request**
```json
{
  "message": "유효하지 않은 URL 형식입니다.",
  "data": null
}
```

**500 Internal Server Error**
```json
{
  "message": "서버에서 오류가 발생했습니다. 잠시 후 다시 시도해주세요.",
  "data": null
}
```

---

# 2. 공구 매력도 평가 (v2 구현예정)
**Endpoint:** `POST /generation/adorable`
<img width="744" alt="image" src="https://github.com/user-attachments/assets/9c998fc3-8b27-4b8a-80e2-7ed31bf2c255" />

#### 요청 예시
```json
{
  "title": "지금 안들어오면 평생 후회하는 공구",
  "name": "펩시제로 라임 355ml 캔",
  "price": 1000,
  "totalAmount": 30,
  "unitAmount": 3,
  "description": "모를수가없죠? 당장 참여하세요",
  "url": "https://..."
}
```
- **필수**
  - `title`: string  
  - `name`: string  
  - `price`: int  
  - `totalAmount`: int  
  - `unitAmount`: int  
  - `description`: string  
- **선택**
  - `url`: string

#### 응답 예시

**200 OK**
```json
{
  "message": "공구 매력도 평가가 완료되었습니다.",
  "data": {
    "score": 87,
    "grade": "A",
    "feedback": "상품 설명이 매력적이고 가격도 경쟁력 있어요!"
  }
}
```
<img width="1396" alt="image" src="https://github.com/user-attachments/assets/8cdeae27-da05-4038-af63-cd2ee970e536" />


**400 Bad Request**
```json
{
  "message": "유효하지 않은 요청입니다.",
  "data": null
}
```

**500 Internal Server Error**
```json
{
  "message": "서버에서 오류가 발생했습니다. 잠시 후 다시 시도해주세요.",
  "data": null
}
```

---

# 3. 익명 채팅방 모더레이션 (v3 구현예정)
**Endpoint:** `POST /generation/moderation`
<img width="1127" alt="image" src="https://github.com/user-attachments/assets/880aaa52-bf02-4cc0-b478-f48df771c3a2" />

#### 요청 예시
```json
{
  "message": "ㅋㅋ 바보들 이걸 왜사냐"
}
```
```json
{
  "message": "보이드는 ... 착해.."
}
```

- **필수**
  - `message`: string
- **선택**
  - (없음)

#### 응답 예시

**200 OK**
```json
{
  "message": "메세지가 올바르게 검증되었습니다.",
  "data": {
    "flagged": true
  }
}
```
```json
{
  "message": "메세지가 올바르게 검증되었습니다.",
  "data": {
    "flagged": false
  }
}
```
<img width="1393" alt="image" src="https://github.com/user-attachments/assets/eeeacfff-5811-4903-b267-18f0044284e2" />

**400 Bad Request**
```json
{
  "message": "요청 형식이 올바르지 않습니다.",
  "data": null
}
```

**500 Internal Server Error**
```json
{
  "message": "서버 내부 오류가 발생했습니다. 잠시 후 다시 시도해주세요.",
  "data": null
}
```

---

# 4. 챗봇 서비스 (v4 구현예정)
**Endpoint:** `POST /generation/query`
<img width="709" alt="image" src="https://github.com/user-attachments/assets/6905180e-fe7c-414c-9a1f-e4ca1baa20eb" />

#### 요청 예시
```json
{
  "query": "마이프로틴 공구 검색해줘"
}
```
```json
{
  "query": "첫번째 공구 수량 3개로 참가해줘"
}
```

- **필수**
  - `query`: string
- **선택**
  - (없음)

#### 응답 예시

**200 OK**
```json
{
  "message": "요청하신 자연어 쿼리를 성공적으로 처리했습니다."
}
```
<img width="1399" alt="image" src="https://github.com/user-attachments/assets/c748a238-357c-4554-ae7a-dc6c068fa99d" />

- 설명: 해당 API가 다른 백엔드 API를 호출합니다.

**400 Bad Request**
```json
{
  "message": "유효하지 않은 자연어 쿼리입니다."
}
```
- 설명: 어떤 API를 호출할 지 판단하지 못한 경우입니다.

**500 Internal Server Error**
```json
{
  "message": "서버에서 오류가 발생했습니다. 잠시 후 다시 시도해주세요."
}
```
