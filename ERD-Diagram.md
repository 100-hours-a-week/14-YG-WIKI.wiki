# 뭉치면산다 ERD

## ERD 작성 기준
- **테이블명**: snake_case, 영문 소문자로 작성.
- **컬럼명**: snake_case, 영문 소문자로 작성.
- **기본키(PK)**: 모든 테이블에 `id INT UNSIGNED AUTO_INCREMENT NOT NULL` 형태로 추가.
- **외래키(FK)**: `[참조테이블명]_id INT UNSIGNED NOT NULL`으로 작성, FK 제약조건 명시.
- **ENUM/상태 컬럼**: 고정된 상태값은 `ENUM` 또는 `VARCHAR(…)` 로 정의. (`OPEN`, `PAID` 등)
- **날짜/시간 컬럼**:  
  - `created_at TIMESTAMP NOT NULL` (생성 시각)  
  - `modified_at TIMESTAMP NOT NULL` (수정 시각, 생성 시에도 동시 업데이트)  
  - `deleted_at TIMESTAMP NULL` (soft delete 플래그)  
- **Soft delete**: 삭제 시 `deleted_at`에 TIMESTAMP 기록, 물리 삭제는 별도 스크립트로 처리.
- **NULL 여부**:  
  - 필수 필드 → `NOT NULL`  
  - 선택 필드 → `NULL`  
- **기본값(default)**:  
  - 수치형 → `0`  
  - BOOLEAN → `false`  
  - ENUM → 첫 번째 값  
- **문자열 길이(VARCHAR)**: 저장할 최대 길이(이모지, URL, 설명 등)를 고려해 설정.
- **주석(Comment)**: 컬럼 설명에 저장 목적·제약·단위 등을 명확히 기술.
- **인덱스**: 자주 검색하거나 조인에 사용되는 컬럼에 인덱스 추가 고려.
- **M:N 매핑**: 다대다 관계는 매핑 테이블로 분리해 관리.

---

## ERD

✏️[ERDcloud](https://www.erdcloud.com/d/NWt6BLDDSmtQx7eeu)

---

### users
<img width="780" alt="Image" src="https://github.com/user-attachments/assets/a787db8b-1315-4c86-8f95-3769d22d9272" />

| 한글컬럼명               | 영문컬럼명         | 타입             | NULL 여부 | 설명                                                                                                                        |
| ------------------------ | ------------------ | ---------------- | --------- | --------------------------------------------------------------------------------------------------------------------------- |
| 유저 아이디               | id                 | INT UNSIGNED     | NOT NULL  | PK                                                                                                                          |
| 이메일                   | email              | VARCHAR(255)     | NOT NULL  | 서비스 로그인, 비밀번호 재설정, 알림 발송 등을 위해 이메일을 필수로 수집합니다.                                              |
| 닉네임                   | nickname           | VARCHAR(50)      | NOT NULL  | 사용자 프로필 및 채팅에서 표시되는 별칭입니다.                                                                               |
| 이름                     | name               | VARCHAR(50)      | NOT NULL  | 실명 인증 이후 한국어·영문 이름 모두 고려할 수 있도록 50자로 제한하였습니다.                                                |
| 전화번호                 | phone_number       | VARCHAR(11)      | NOT NULL  | 공동구매 특성상 실명제 검증을 위해 필수 수집하는 데이터입니다.                                                              |
| 비밀번호                 | password           | VARCHAR(60)      | NOT NULL  | BCrypt 해시 결과가 60자를 초과하지 않으므로 60자로 제한하였습니다.                                                           |
| 은행명                   | account_bank       | VARCHAR(30)      | NULL      | 토스페이·KFTC 실명인증 API 공통 지원 은행명을 저장합니다. 최대 7글자 은행명을 안전히 저장하기 위해 30자로 제한했습니다.     |
| 계좌번호                 | account_number     | VARCHAR(32)      | NULL      | 민감정보인 계좌번호를 AES‑256으로 암호화 후 Base64 인코딩하여 저장합니다. 보통 10~15자리 → 인코딩 시 약 22자가 되므로 32자로 제한했습니다. |
| 프로필 이미지             | image_url          | VARCHAR(512)     | NULL      | AWS S3에 저장된 보안 토큰 포함 URL이 길어질 수 있어 512자로 제한했습니다.                                                    |
| 사용자 유형               | type               | VARCHAR(30)      | NOT NULL  | 초기 운영 시 관리자·일반 계정 구분용 컬럼입니다.                                                                             |
| 사용자 상태               | status               | VARCHAR(30)      | NOT NULL  | 사용자의 상태를 '활성', '연기 상태(탈퇴 후 1주일 이내)', '비활성(삭제)'로 관리합니다.   |
| 가입 시각                 | joined_at          | TIMESTAMP        | NOT NULL  | 가입일 기반 이벤트(가입 기념 쿠폰, 웰컴 이메일 등) 진행을 위해 기록합니다.                                                   |
| 수정 시각    | modified_at        | TIMESTAMP        | NULL      | 소프트 삭제 처리 시점을 기록하는 플래그입니다.                                                                                |
| 로그아웃 시각             | logout_at          | TIMESTAMP        | NULL      | 사용자가 마지막으로 로그아웃한 시각을 기록합니다.                                                                            |
| 탈퇴 시각(soft delete)    | deleted_at        | TIMESTAMP        | NULL      | 소프트 삭제 처리 시점을 기록하는 플래그입니다.                                                                                |

---

### token
<img width="602" alt="Image" src="https://github.com/user-attachments/assets/8b2fbb0e-00d7-4761-9608-0bdb693162ca" />

| 한글컬럼명           | 영문컬럼명   | 타입            | NULL 여부 | 설명                                                                                                       |
| -------------------- | ------------ | --------------- | --------- | ---------------------------------------------------------------------------------------------------------- |
| 토큰 아이디 (PK)     | id           | INT UNSIGNED    | NOT NULL  | PK                                                                                                         |
| 유저 아이디 (FK)      | user_id      | INT UNSIGNED    | NOT NULL  | FK(User.id). 유저가 존재해야 토큰을 발급할 수 있습니다.                                                     |
| 리프레시 토큰         | token        | VARCHAR(2048)   | NOT NULL  | Azure AD, AWS Cognito 등 길이 긴 토큰을 대비해 2048자로 설정했습니다.                                      |
| 만료 시간 (초)       | expired_at   | INT UNSIGNED    | NOT NULL  | OAuth 표준과 동일하게 초 단위로 기록합니다.                                                                 |

---

### oauth
<img width="739" alt="Image" src="https://github.com/user-attachments/assets/2320a880-02c9-42a9-8725-86e2fa440ae7" />

| 한글컬럼명           | 영문컬럼명   | 타입            | NULL 여부 | 설명                                                                                                               |
| -------------------- | ------------ | --------------- | --------- | ------------------------------------------------------------------------------------------------------------------ |
| OAuth 아이디 (PK)     | id           | INT UNSIGNED    | NOT NULL  | PK                                                                                                                 |
| 유저 아이디 (FK)      | user_id      | INT UNSIGNED    | NOT NULL  | FK(User.id). 유저가 존재해야 OAuth 정보를 연동할 수 있습니다.                                                     |
| 제공자              | provider     | VARCHAR(20)     | NOT NULL  | ex) `google`, `kakao`, `naver` 등. 영문 소문자로 20자 제한.                                                         |
| 제공자 사용자 ID      | provider_id  | VARCHAR(50)     | NOT NULL  | OAuth 제공자가 발급하는 사용자 식별자(ID). 보통 ~30자이므로 50자로 여유를 두었습니다.                               |
| 리프레시 토큰         | token        | VARCHAR(2048)   | NOT NULL  | Azure AD, AWS Cognito 등 길이 긴 토큰을 대비해 2048자로 설정했습니다.                                              |
| 만료 시간 (초)       | expired_at   | INT UNSIGNED    | NOT NULL  | OAuth 표준과 동일하게 초 단위로 기록합니다.                                                                         |

---

### notification
<img width="569" alt="Image" src="https://github.com/user-attachments/assets/6f3fabf5-ed21-4156-b2f1-5bbe031d1ba5" />

| 한글컬럼명        | 영문컬럼명    | 타입            | NULL 여부 | 설명                                                                                                                                                                  |
| ----------------- | ------------- | --------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 알림 아이디       | id            | INT UNSIGNED    | NOT NULL  | **PK**로 사용되며, 각 알림을 고유하게 식별합니다. `AUTO_INCREMENT` 설정으로 레코드 생성 시 자동으로 순차 증가합니다.                                                  |
| 유저 아이디       | user_id       | INT UNSIGNED    | NOT NULL  | 알림을 수신할 사용자 식별자입니다. `User.id`를 참조하는 외래키(FK) 제약을 걸어, 반드시 유효한 사용자에게만 알림이 발송되도록 보장합니다.                               |
| 알림 타입         | type          | VARCHAR(50)     | NULL      | 알림의 분류를 나타냅니다. 기본값은 `'NORMAL'`이고, 환불 등 특수 알림은 `'REFUND'`로 사용할 수 있습니다. 50자 제한으로 다양한 유형을 확장 가능하도록 설계했습니다.    |
| 알림 메시지       | message       | VARCHAR(300)    | NOT NULL  | 사용자에게 보여줄 알림 내용을 저장합니다. 최대 300자까지 허용하여 충분한 설명이 가능하며, 프론트엔드에서 템플릿 혹은 변수 치환 방식으로 동적 메시지를 구성할 수 있습니다. |
| 알림 생성 시각    | created_at    | TIMESTAMP       | NOT NULL  | 레코드가 삽입된 시점을 기록합니다. 기본값 `CURRENT_TIMESTAMP`를 사용해 별도 로직 없이도 자동으로 생성 시각이 설정됩니다.                                               |
| 알림 읽음 여부    | read_at       | BOOLEAN         | NOT NULL  | 사용자가 알림을 확인했는지 플래그로 기록합니다. 기본값 `FALSE`이며, 확인 시 `TRUE`로 업데이트됩니다. (추후 `read_at_ts` 같은 TIMESTAMP 컬럼 추가로 읽음 시각을 보관할 수 있습니다.) |



### group_buying
<img width="704" alt="Image" src="https://github.com/user-attachments/assets/156f99e4-2350-4057-bb65-ac196f6bd94a" />

| 한글컬럼명            | 영문컬럼명           | 타입            | NULL 여부 | 설명                                                                                                             |
| --------------------- | -------------------- | --------------- | --------- | ---------------------------------------------------------------------------------------------------------------- |
| 게시글 아이디 (PK)     | id                   | INT UNSIGNED    | NOT NULL  | PK                                                                                                                |
| 작성자 유저 아이디 (FK) | user_id              | INT UNSIGNED    | NOT NULL  | FK(User.id). 공구 게시글을 작성한 유저가 반드시 존재해야 합니다.                                                  |
| 제목                  | title                | VARCHAR(120)    | NOT NULL  | 이모지(4바이트) 포함 최대 30글자 → 120자로 제한했습니다.                                                         |
| 상품 이름             | name                 | VARCHAR(255)    | NOT NULL  | 상품 전체명·브랜드명 저장용입니다.                                                                                 |
| 상품 URL              | url                  | VARCHAR(2048)   | NULL      | RFC 표준에 따라 2000자 이하 URL 예상 → 2048자로 제한했습니다.                                                     |
| 개별 가격             | price                | INT UNSIGNED    | NOT NULL  | 원 단위 정수로 저장합니다.                                                                                         |
| 전체 수량             | total_amount         | INT UNSIGNED    | NOT NULL  | 공구 성사 기준 수량. 최소 2개(자연수)이므로 UNSIGNED.                                                             |
| 잔여 수량             | left_amount          | INT UNSIGNED    | NULL      | 전체 수량–주문 수량으로 계산됩니다. 최소 0이므로 UNSIGNED.                                                         |
| 주문 단위             | unit_amount          | INT UNSIGNED    | NOT NULL  | 전체 수량의 약수로만 주문 가능 → 최소 1, UNSIGNED.                                                                 |
| 상세 설명             | description          | VARCHAR(2000)   | NULL      | 사용자의 편의성·표현 자유를 위해 2000자로 여유를 두었습니다.                                                       |
| 뱃지             | badge                | VARCHAR(60)    | NULL  | AI가 해당 공구에 대해 발급한 뱃지를 등록합니다.                                                                                        |
| 마감 일자             | due_date             | TIMESTAMP        | NOT NULL  | 현재 시각 이후만 지정 가능합니다.                                                                                 |
| 거래 장소             | location             | VARCHAR(255)    | NOT NULL  | MVP 단계 직거래 장소 고정: “카카오테크 부트캠프 교육장” (향후 자유 입력)                                              |
| 픽업 일자             | pickup_date          | TIMESTAMP        | NOT NULL  | 현재 시각 이후만 지정 가능합니다.                                                                                 |
| 관심 수               | wish_count           | INT UNSIGNED    | NOT NULL  | 기본 0, 음수 불가 → UNSIGNED. 불필요한 JOIN 방지를 위해 컬럼으로 관리합니다.                                       |
| 조회 수               | view_count           | INT UNSIGNED    | NOT NULL  | 기본 0, 음수 불가 → UNSIGNED. 불필요한 JOIN 방지를 위해 컬럼으로 관리합니다.                                       |
| 참여자 수             | participant_count    | INT UNSIGNED    | NOT NULL  | 실제 주문 완료된 유저 수 집계용. 기본 0, UNSIGNED.                                                                  |
| 진행 상태             | post_status          | VARCHAR(30)     | NOT NULL  | `OPEN`(공구 중), `CLOSED`(공구 마감), `ENDED`(공구 종료).                                                             |
| 픽업 일자 변경 사유    | pickup_change_reason | VARCHAR(255) | NULL      | 픽업 일자 변경 시 사유 저장용(필수 작성) → 알림 발송 자료로 사용합니다.                                                     |
| 생성 시각             | created_at           | TIMESTAMP       | NOT NULL  | 생성 시점을 기록합니다.                                                                                           |
| 수정 시각             | modified_at          | TIMESTAMP       | NOT NULL  | 생성 시에도 동시 업데이트 → NOT NULL.                                                                              |
| 삭제 시각             | deleted_at           | TIMESTAMP       | NULL      | 소프트 삭제 플래그 겸 삭제 시각 기록용입니다.                                                                      |

---

### image
<img width="641" alt="Image" src="https://github.com/user-attachments/assets/9fee7495-670c-4378-aa6c-d469ff9e9660" />

| 한글컬럼명        | 영문컬럼명      | 타입             | NULL 여부 | 설명                                                                                         |
| ----------------- | --------------- | ---------------- | --------- | -------------------------------------------------------------------------------------------- |
| 이미지 아이디 (PK) | id              | INT UNSIGNED     | NOT NULL  | PK                                                                                          |
| 게시글 아이디 (FK) | post_id         | INT UNSIGNED     | NOT NULL  | FK(Post.id). 해당 공구글이 존재해야 이미지를 삽입할 수 있습니다.                             |
| 이미지 URL        | image_url             | VARCHAR(512)     | NOT NULL  | 보안 토큰 포함 URL이 길어질 수 있어 512자로 제한했습니다.                                     |
| 리사이즈 Image URL | image_url_resized     | VARCHAR(512)     | NULL      | 초과 크기 이미지 리사이즈 후 저장용입니다.                                                   |
| 순서              | image_seq_no   | INT UNSIGNED     | NOT NULL  | 공구글 내 이미지 표시 순서를 관리합니다. 기본 0.                                            |
| 썸네일 여부        | thumbnail       | BOOLEAN          | NOT NULL  | 썸네일 이미지인 경우 `true`, 아니면 `false`로 설정합니다.                                    |

---

### role
<img width="542" alt="Image" src="https://github.com/user-attachments/assets/37b2af01-2ca7-4005-8e97-f5061a94aeda" />

| 한글컬럼명      | 영문컬럼명  | 타입           | NULL 여부 | 설명                                                                                              |
| --------------- | ---------- | -------------- | --------- | ------------------------------------------------------------------------------------------------- |
| 역할 아이디 (PK) | id         | INT UNSIGNED   | NOT NULL  | PK                                                                                                |
| 유저 아이디 (FK)  | user_id    | INT UNSIGNED   | NOT NULL  | FK(User.id). 유저가 존재해야 역할을 부여할 수 있습니다.                                            |
| 게시글 아이디 (FK)| post_id    | INT UNSIGNED   | NOT NULL  | FK(Post.id). 공구글이 존재해야 해당 유저의 역할을 지정할 수 있습니다.                              |
| 역할명           | role       | VARCHAR(30)    | NOT NULL  | (`HOST`, `PARTICIPANT`, `ADMIN`)로 구분합니다.                                                   |

---

### wish
<img width="532" alt="Image" src="https://github.com/user-attachments/assets/19c4168d-7813-4a0f-8895-d09abcb3fed7" />

| 한글컬럼명      | 영문컬럼명  | 타입           | NULL 여부 | 설명                                                                                              |
| --------------- | ---------- | -------------- | --------- | ------------------------------------------------------------------------------------------------- |
| 관심 아이디 (PK) | id         | INT UNSIGNED   | NOT NULL  | PK                                                                                                |
| 유저 아이디 (FK)  | user_id    | INT UNSIGNED   | NOT NULL  | FK(User.id). 유저가 존재해야 관심 등록을 할 수 있습니다.                                          |
| 게시글 아이디 (FK)| post_id    | INT UNSIGNED   | NOT NULL  | FK(Post.id). 공구글이 존재해야 관심 목록에 등록할 수 있습니다.                                     |

---

### orders
<img width="702" alt="Image" src="https://github.com/user-attachments/assets/a1372c69-c1a6-4514-9a84-e0f5f2f1fb45" />

| 한글컬럼명        | 영문컬럼명      | 타입                            | NULL 여부 | 설명                                                                                    |
| ----------------- | --------------- | ------------------------------- | --------- | --------------------------------------------------------------------------------------- |
| 주문 아이디 (PK)   | id              | INT UNSIGNED                    | NOT NULL  | PK                                                                                      |
| 유저 아이디 (FK)    | user_id         | INT UNSIGNED                    | NOT NULL  | FK(User.id). 유저가 존재해야 주문을 할 수 있습니다.                                       |
| 게시글 아이디 (FK)  | post_id         | INT UNSIGNED                    | NOT NULL  | FK(Post.id). 공구글이 존재해야 해당 공구에 주문이 발생합니다.                             |
| 주문 상태         | order_status    | VARCHAR(20)                     | NOT NULL  | (`PENDING`, `PAID`, `CANCELED`) 주문 생성, 결제 완료, 취소 여부를 구분합니다.                         |
| 구매 개수         | quantity        | INT UNSIGNED                    | NOT NULL  | 유저가 주문한 상품 개수. UNSIGNED.                                                        |
| 확인 여부         | confirmation    | ENUM(`CONFIRMED`,`UNCONFIRMED`)| NOT NULL  | 주문 확인 상태를 명확히 구분하기 위해 ENUM 사용.                                         |
| 생성 시각         | created_at      | TIMESTAMP                       | NOT NULL  | 주문 발생 시점을 기록합니다.                                                             |
| 삭제 시각(취소)     | deleted_at      | TIMESTAMP                       | NULL      | 주문 취소 시 소프트 삭제 용도로 사용합니다.                                              |

---

### payment
<img width="747" alt="Image" src="https://github.com/user-attachments/assets/69e5269c-de97-4126-86a8-db3f8d6a9d58" />

| 한글컬럼명        | 영문컬럼명        | 타입           | NULL 여부 | 설명                                                                                                      |
| ----------------- | ----------------- | -------------- | --------- | --------------------------------------------------------------------------------------------------------- |
| 결제 아이디 (PK)   | id                | INT UNSIGNED   | NOT NULL  | PK                                                                                                         |
| 주문 아이디 (FK)    | order_id          | INT UNSIGNED   | NOT NULL  | FK(Order.id). 특정 주문에 대한 결제 정보이므로 FK로 연결했습니다.                                           |
| 결제 수단          | pay_method    | VARCHAR(20)    | NOT NULL  | PG사 공통 코드 길이 20자 이내 → 20자로 제한했습니다.                                                       |
| 결제 키            | pay_key       | VARCHAR(100)   | NOT NULL  | TossPayments paymentKey, KakaoPay TID 등 고유 식별자. 최대 50자 수준 → 100자로 잡아 넉넉히 설정했습니다.    |
| 결제 금액          | amount       | INT UNSIGNED   | NOT NULL  | 원화 단위(정수)로 저장합니다.                                                                               |
| 결제 상태          | status    | VARCHAR(20)    | NOT NULL  | (`PENDING`, `SUCCESS`, `FAILED`, `CANCELED`) 등 유연하게 확장 가능하도록 VARCHAR로 지정했습니다.            |

---

### chat_room
<img width="601" alt="Image" src="https://github.com/user-attachments/assets/e4b85161-2616-46a2-99f3-c04660463782" />

| 한글컬럼명         | 영문컬럼명           | 타입           | NULL 여부 | 설명                                                                                         |
| ------------------ | -------------------- | -------------- | --------- | -------------------------------------------------------------------------------------------- |
| 채팅방 아이디 (PK)  | id                   | INT UNSIGNED   | NOT NULL  | PK                                                                                           |
| 게시글 아이디 (FK)  | post_id              | INT UNSIGNED   | NOT NULL  | FK(Post.id). 게시글 기반 채팅 지원을 위해 FK로 지정했습니다.                                 |
| 채팅방 유형         | type                 | VARCHAR(20)    | NOT NULL  | `게시글` 또는 `DM`(1:1 대화)으로 구분합니다.                                                |
| 참가 인원          | participants_count   | INT UNSIGNED   | NOT NULL  | 현재 채팅방에 참여 중인 인원 수입니다. 기본 0, UNSIGNED.                                      |
| 생성 시각          | created_at           | TIMESTAMP      | NOT NULL  | 채팅방 생성 시점을 기록합니다.                                                               |

---

### chat_participant
<img width="568" alt="Image" src="https://github.com/user-attachments/assets/6272146b-db1f-431e-adf9-94bdac8d2931" />

| 한글컬럼명           | 영문컬럼명      | 타입           | NULL 여부 | 설명                                                                                                       |
| -------------------- | --------------- | -------------- | --------- | ---------------------------------------------------------------------------------------------------------- |
| 참가자 아이디 (PK)    | id              | INT UNSIGNED   | NOT NULL  | PK                                                                                                          |
| 채팅방 아이디 (FK)    | chat_room_id    | INT UNSIGNED   | NOT NULL  | FK(ChatRoom.id). 사용자가 참여할 채팅방을 지정합니다.                                  |
| 유저 아이디 (FK)       | user_id         | INT UNSIGNED   | NOT NULL  | FK(User.id). 채팅방에 참여할 사용자를 지정합니다.   |

---

### chat_message
<img width="579" alt="Image" src="https://github.com/user-attachments/assets/dd271b1c-7b3c-4fa5-ab0b-92a08dc4b298" />

| 한글컬럼명            | 영문컬럼명        | 타입            | NULL 여부 | 설명                                                                                          |
| --------------------- | ----------------- | --------------- | --------- | --------------------------------------------------------------------------------------------- |
| 메시지 아이디 (PK)     | id                | INT UNSIGNED    | NOT NULL  | PK                                                                                            |
| 작성자(참가자) ID       | participant_id    | INT UNSIGNED    | NOT NULL  | FK(ChatParticipant.id). 유저 아닌 참가자 엔티티 참조                                         |
| 채팅방 ID             | chat_room_id      | INT UNSIGNED    | NOT NULL  | FK(ChatRoom.id). 메시지 분리를 위해 FK로 지정                                                |
| 내용                  | content           | VARCHAR(3000)   | NOT NULL  | 한글·이모티콘·영문 등 포함 가능 → 3000자로 여유 둠                                           |
| 읽은 인원 수           | view_count        | INT UNSIGNED    | NOT NULL  | 메시지 읽음 인원 반영용. 최소 0이므로 UNSIGNED                                                |
| 전송 시각             | created_at        | TIMESTAMP       | NOT NULL  | 메시지 전송 시점을 기록합니다.                                                               |

---

### message_read
<img width="645" alt="Image" src="https://github.com/user-attachments/assets/85a16409-6994-4e6a-b7d2-d1e86a6deb44" />

| 한글컬럼명            | 영문컬럼명      | 타입         | NULL 여부 | 설명                                                                                                     |
| --------------------- | --------------- | ------------ | --------- | -------------------------------------------------------------------------------------------------------- |
| 읽음 상태 아이디 (PK)  | id              | INT UNSIGNED | NOT NULL  | PK                                                                                                        |
| 참가자 아이디 (FK)      | participant_id  | INT UNSIGNED | NOT NULL  | 읽음을 '행할' 채팅방 참가자를 지정합니다.
| 메시지 아이디 (FK)      | message_id      | INT UNSIGNED | NOT NULL  | 읽음을 '당할' 메시지를 지정합니다.
| 읽은 시각             | read_at         | TIMESTAMP    | NULL      | 사용자가 해당 메시지를 읽은 시점을 기록합니다.                                                          |

---

### group_buying_category
<img width="598" alt="Image" src="https://github.com/user-attachments/assets/77ba4381-13a5-44f9-948c-8f970bba7ac7" />

| 한글컬럼명            | 영문컬럼명        | 타입           | NULL 여부 | 설명                                     |
| --------------------- | ----------------- | -------------- | --------- | ---------------------------------------- |
| 매핑 아이디 (PK)       | id                | INT UNSIGNED   | NOT NULL  | PK, AUTO_INCREMENT                       |
| 게시글 아이디 (FK)     | group_buying_id   | INT UNSIGNED   | NOT NULL  | FK(Post.id). 공구글과 카테고리 매핑 관리   |
| 카테고리 아이디 (FK)   | category_id       | INT UNSIGNED   | NOT NULL  | FK(Category.id). 공구글과 카테고리 매핑 관리   |

---

### category
<img width="549" alt="Image" src="https://github.com/user-attachments/assets/dbe2a6f4-70f6-475b-9fb3-9ddfc982272f" />

| 한글컬럼명            | 영문컬럼명      | 타입          | NULL 여부 | 설명                                |
| --------------------- | --------------- | ------------- | --------- | ----------------------------------- |
| 카테고리 아이디 (PK)   | id              | INT UNSIGNED  | NOT NULL  | PK                                  |
| 이름                  | name            | VARCHAR(80)   | NOT NULL  | 이모티콘을 포함하여 길이를 20자로 제한  |
