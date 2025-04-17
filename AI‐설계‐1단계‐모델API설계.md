# API 명세 설계
[구글독스-API-명세](https://docs.google.com/spreadsheets/d/1F32ADK1x6Ey-Ht-vKNqrSAuR5tmRZYKyhWTxhGtHeUE/edit?gid=1657780482#gid=1657780482)

### 상품 상세 설명 생성
**Endpoint:** `POST /generation/description`

<img width="1408" alt="image" src="https://github.com/user-attachments/assets/7902acc8-27c7-40e2-8cd0-c2627dc54f99" />

#### 요청 예시
```json
{
  "url": "https://myprotein/link"
}
```

- **필수**
  - `url`: String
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

### 자연어 쿼리 서비스
**Endpoint:** `POST /generation/query`
<img width="1022" alt="image" src="https://github.com/user-attachments/assets/4a601629-9bd9-488c-8e32-081edf4dfd37" />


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
  - `query`: String
- **선택**
  - (없음)

#### 응답 예시

**200 OK**
```json
{
  "message": "요청하신 자연어 쿼리를 성공적으로 처리했습니다."
}
```
<img width="1393" alt="image" src="https://github.com/user-attachments/assets/a325973a-0075-4c71-89b5-1a1104d82f8d" />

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

---

### 공구 매력도 평가
**Endpoint:** `GET /generation/adorable`

<img width="804" alt="image" src="https://github.com/user-attachments/assets/fc406de0-a9a5-4ec6-ad8b-0282b9a5280c" />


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
  - `title`: String  
  - `name`: String  
  - `price`: int  
  - `totalAmount`: int  
  - `unitAmount`: int  
  - `description`: text  
- **선택**
  - `url`: String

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
<img width="1393" alt="image" src="https://github.com/user-attachments/assets/66b0200a-6b0b-4964-82b1-d012327222da" />

- 등급 기준:
  - 0~4 : FFF  
  - 5~19 : E  
  - 20~39 : D  
  - 40~59 : C  
  - 60~79 : B  
  - 80~95 : A  
  - 96~100 : SSS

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

### 익명 채팅방 감시
**Endpoint:** `POST /generation/moderation`

<img width="610" alt="image" src="https://github.com/user-attachments/assets/57c294eb-9bcd-4279-9b76-82cdd0193ee6" />


#### 요청 예시
```json
{
  "message": "ㅋㅋ 신들 이걸 왜사냐"
}
```
```json
{
  "message": "보이드는 ... 착해.."
}
```

- **필수**
  - `message`: String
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