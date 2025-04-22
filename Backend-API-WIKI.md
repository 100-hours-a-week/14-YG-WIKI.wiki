```markdown
## 회원가입

**URL**: `POST /api/users`  
**설명**: 회원가입 시 필수 정보를 받아 User테이블에 저장합니다  

**Request Header**:
```
Content-Type: application/json;charset=UTF-8
```

**Request Body**:
```json
{
  "email" : "이메일",
  "password" : "비밀번호"
}
```

**성공 응답**:
```json
{
  "message": "회원가입이 완료되었습니다. 추가 정보를 입력해주세요.",
  "data": {
    "userId": 유저ID,
    "nextStep": "ADDITIONAL_INFO_REQUIRED",
    "redirectUrl": "회원 정보 추가 기입 프론트 url"
  }
}
```

**오류 응답**:
```json
{
  "message": "이메일의 형식이 올바르지 않습니다.",
  "data": null
}
```
```json
{
  "message": "비밀번호가 올바르지 않습니다.
(숫자와 영어, 특수문자로 이루어진 8자 이상, 30자 이하의 문자열,
특수 문자(!@#$%^*+=-) 한개 이상 입력)",
  "data": null
}
```
```json
{
  "message": "이미 등록된 이메일입니다.",
  "data": null
}
```
```json
{
  "message": "회원가입 처리 중 오류가 발생했습니다.",
  "data": null
}
```

---

## 사용자 정보 수집

**URL**: `PATCH /api/users/{userId}`  
**설명**: 회원가입 시, 추가 정보를 받아 User테이블에 저장합니다  

**Request Header**:
```
Content-Type: application/json;charset=UTF-8
```

**Request Body**:
```json
{
  "nickname" : "닉네임",
  "name" : "실명",
  "phone_number" : "전화번호",
  "account_bank" : "은행명",
  "account_number" : "계좌번호",
  "image_url" : "프로필이미지url"
}
```

**성공 응답**:
```json
{
  "message": "추가 정보가 저장되었습니다.",
  "data": null
}
```

**오류 응답**:
```json
{
  "message": "닉네임이 올바르지 않습니다.
2자 이상 12자 이하의 닉네임을 입력해주세요",
  "data": null
}
```
```json
{
  "message": "실명이 올바르지 않습니다.
2자 이상 50자 이하의 닉네임을 입력해주세요",
  "data": null
}
```
```json
{
  "message": "전화번호가 올바르지 않습니다.
‘-’을 제외한 숫자만 입력, 최대 11글자 입력 가능합니다.",
  "data": null
}
```
```json
{
  "message": "은행명이 올바르지 않습니다.",
  "data": null
}
```
```json
{
  "message": "계좌번호가 올바르지 않습니다.
하이픈(-) 제거한 숫자만 입력해주세요.",
  "data": null
}
```
```json
{
  "message": "이미 등록된 전화번호 또는 닉네임입니다.",
  "data": null
}
```
```json
{
  "message": "회원가입 처리 중 오류가 발생했습니다.",
  "data": null
}
```

---
```