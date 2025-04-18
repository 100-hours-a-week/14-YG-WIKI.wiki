### ERD 

✏️[ERDcloud](https://www.erdcloud.com/d/cwqJiiY37e2XnzZZJ)


### User

| 한글컬럼명   | 영문컬럼명    | 타입           | NULL 여부 | 설명                                                                                     |
| ------------ | -------------- | -------------- | ---------- | ---------------------------------------------------------------------------------------- |
| 유저 아이디   | id             | INT UNSIGNED   | NOT NULL   | PK                                                                                       |
| 프로필 이미지 | image_url      | VARCHAR(512)   | NULL       | AWS s3에 저장한 URL을 관리하기 위해 길이 제한을 512로 설정하였습니다.                      |
| 이름          | name           | VARCHAR(50)    | NOT NULL   | 실명 인증을 통해 정보를 받아오는 구조로 확장할 예정이라 한국어 이름, 영문 이름을 모두 고려하여 길이 제한을 50으로 설정하였습니다. |
| 전화번호      | phone_number   | VARCHAR(11)    | NOT NULL   | 공동구매라는 특성상 실명제를 염두해두고 있기 때문에 필수로 수집하는 전화번호 데이터를 아이디로 사용하기로 결정했습니다.           |
| 비밀번호      | password       | VARCHAR(60)    | NOT NULL   | BCrypt 해시 결과는 60자를 초과하지 않기 때문에 길이 제한을 60으로 설정하였습니다.       |
| 사용자 유형    | type           | VARCHAR(30)    | NOT NULL   | 초기 솔루션식 운영 시 관리자 계정과 일반 계정을 분리하기 위해 존재합니다.               |
| 가입 시각     | joined_at      | TIMESTAMP      | NOT NULL   | 추가 확장 시 가입일에 따른 이벤트를 진행하기 위해 수집하는 데이터입니다.                |
| 탈퇴 시각     | deleted_at     | TIMESTAMP      | NULL       | 유저의 탈퇴 정보를 추적하는 FLAG입니다. 유저 탈퇴 시 60일(5,184,000초) 이내에 재로그인하지 않으면 hard delete됩니다. 60일 전에는 soft delete를 통해 유저의 모든 정보를 유지합니다. |

### Token

| 한글컬럼명      | 영문컬럼명  | 타입           | NULL 여부 | 설명                                                                                                       |
| --------------- | ----------- | -------------- | ---------- | ---------------------------------------------------------------------------------------------------------- |
| 토큰 아이디(PK) | id          | INT UNSIGNED   | NOT NULL   | PK                                                                                         |
| 유저 아이디(FK)  | user_id     | INT UNSIGNED   | NOT NULL   | FK(User.id) 유저가 존재해야 토큰을 발급할 수 있기에 FK로 설정하였습니다.                                    |
| refresh 토큰      | token       | VARCHAR(2048)  | NOT NULL   | Azure AD, AWS Cognito 같은 토큰 길이가 매우 긴 경우를 대비해 크기를 2048로 설정하였습니다.                  |
| 만료 시간        | expired_at  | INT UNSIGNED   | NOT NULL   | 각 리프레시 토큰의 만료 시간입니다. 단위는 OAuth에서 제공하는 리프레시 토큰과 단위가 같도록 초로 설정하였습니다. |

### OAuth

| 한글컬럼명       | 영문컬럼명   | 타입           | NULL 여부 | 설명                                                                                                     |
| ---------------- | ----------- | -------------- | ---------- | -------------------------------------------------------------------------------------------------------- |
| OAuth 아이디(PK) | id          | INT UNSIGNED   | NOT NULL   | PK                                                                                       |
| 유저 아이디(FK)   | user_id     | INT UNSIGNED   | NOT NULL   | FK(User.id) 유저가 존재해야 OAuth를 이용할 수 있기에 FK로 설정하였습니다.                               |
| 서비스 제공자     | provider    | VARCHAR(20)    | NOT NULL   | OAuth 제공 서비스명 ex)google, kakao, naver 등의 이름을 영문명으로 기록하기 위해 크기를 20으로 설정하였습니다 |
| 서비스 아이디     | provider_id | VARCHAR(50)    | NOT NULL   | OAuth Provider에서 제공하는 사용자 ID는 약 30자까지이기에 여유를 두고 크기를 50으로 설정하였습니다.         |
| refresh 토큰       | token       | VARCHAR(2048)  | NOT NULL   | Azure AD, AWS Cognito 같은 토큰 길이가 매우 긴 경우를 대비해 크기를 2048로 설정하였습니다.                |
| 만료일자         | expired_at  | INT UNSIGNED   | NOT NULL   | 각 리프레시 토큰의 만료 시간입니다. 단위는 OAuth에서 제공하는 리프레시 토큰과 단위가 같도록 초로 설정하였습니다. |

### UserAccount

| 한글컬럼명    | 영문컬럼명      | 타입         | NULL 여부 |   설명   |
| ------------- | -------------- | ------------ | ---------- | ---- |
| 계좌 아이디    | id             | INT UNSIGNED | NOT NULL   | PK  |
| 유저 아이디(FK) | user_id        | INT UNSIGNED | NOT NULL   | 계좌를 가지는 사용자가 반드시 존재해야 하므로 user_id를 FK로 받습니다. |
| 은행명         | bank           | VARCHAR(30)  | NOT NULL   | 토스페이 API와 KFTC 계좌 실명 인증 API에서 공통으로 지원하는 은행 목록을 저장하는 컬럼입니다. 최대 7글자인 은행명을 안전하게 저장하기 위해 길이를 30으로 제한했습니다. |
| 계좌번호       | account_number | VARCHAR(32)  | NOT NULL   | 민감정보에 해당하는 계좌번호를 AES-256으로 암호화한 뒤 Base64로 인코딩할 예정입니다. 대부분의 계좌 번호는 10~15글자이고 Base64 인코딩 시 22자의 문자열을 생성하는데 이를 안전하게 저장하기 위해 길이 제한을 32로 설정하였습니다. |

### Post

| 한글컬럼명           | 영문컬럼명         | 타입            | NULL 여부 | 설명                                                                                           |
| -------------------- | ------------------ | --------------- | ---------- | ---------------------------------------------------------------------------------------------- |
| 게시글 아이디(PK)    | id                 | INT UNSIGNED    | NOT NULL   | PK                                                                                             |
| 유저 아이디(FK)       | user_id            | INT UNSIGNED    | NOT NULL   | 공구 게시글을 작성한 사용자가 존재해야 하기 때문에 user_id를 FK로 받습니다.                      |
| 제목                 | title              | VARCHAR(120)    | NOT NULL   | 이모지(4byte) 포함하여 최대 30글자를 작성할 수 있도록 길이 제한을 120으로 설정하였습니다.     |
| 상품 이름             | name               | VARCHAR(255)    | NOT NULL   | 상품의 전체명 또는 브랜드명을 저장하기 위한 컬럼입니다.                                          |
| 상품 URL             | url                | VARCHAR(2048)   | NULL       | RFC 표준에 따라 2000자 이하를 기대하여 길이 제한을 2048로 설정하였습니다.                    |
| 상품 가격             | price              | INT UNSIGNED    | NOT NULL   | 공구 상품의 개별 가격입니다.                                                                    |
| 상품 전체 수량        | total_amount       | INT UNSIGNED    | NOT NULL   | 공구 성사 기준을 위한 전체 수량으로 최소 수량은 2개(자연수)이기 때문에 INT UNSIGNED로 지정했습니다. |
| 상품 남은 수량        | left_amount        | INT UNSIGNED    | NULL       | 남은 수량은 전체 수량에서 참여자들의 주문 수량을 뺀 값으로 계산되며, 최소 0개이기 때문에 INT UNSIGNED로 지정했습니다. |
| 상품 주문 단위        | unit_amount        | INT UNSIGNED    | NOT NULL   | 상품 주문 단위는 전체 수량의 약수로 계산되며, 최소 1개이기 때문에 INT UNSIGNED로 지정했습니다.  |
| 상품 상세 설명        | description        | VARCHAR(2000)   | NULL       | 사용자의 편의성과 자유성을 부여하기 위해 길이를 2000으로 제한하였습니다.                      |
| 마감 일자             | due_date           | DATETIME        | NOT NULL   | 공구의 마감일자는 현재 시간 이후만 지정 가능합니다.                                            |
| 거래 장소             | location           | VARCHAR(255)    | NOT NULL   | 공구의 주최자가 직거래를 위해 지정하는 거래 장소입니다. MVP 단계에서는 “카카오테크 부트캠프 교육장”으로 고정됩니다. |
| 픽업 일자             | pickup_date        | DATETIME        | NOT NULL   | 현재 날짜 이후로만 지정 가능합니다.                                                         |
| 관심 수              | wish_count         | INT UNSIGNED    | NOT NULL   | 게시글에 관심을 누른 횟수입니다. 기본값은 0이고 음수는 불가능하므로 UNSIGNED입니다. 불필요한 join을 방지하기 위해 컬럼으로 지정했습니다. |
| 조회 수              | view_count         | INT UNSIGNED    | NOT NULL   | 게시글을 조회한 횟수입니다. 마찬가지로 기본값은 0이고 음수는 불가능하므로 UNSIGNED입니다. 불필요한 join을 방지하기 위해 컬럼으로 지정했습니다. |
| 공구 진행 상태         | post_status        | VARCHAR(30)     | NOT NULL   | OPEN(공구 중), CLOSED(공구 마감), ENDED(공구 종료)로 공구의 진행 상태를 나타내는 컬럼입니다. |
| 생성 시각             | created_at         | TIMESTAMP       | NOT NULL   | 생성 시각을 관리하기 위한 컬럼입니다.                                                         |
| 픽업 일자 변경 사유    | date_modification_reason | VARCHAR(255) | NULL       | 픽업 일자 변경 시 사유를 수집하고 사용자들에게 알람을 보내기 위한 컬럼입니다.                   |
| 수정 시각             | modified_at        | TIMESTAMP       | NOT NULL   | 수정 시간을 관리하기 위한 FLAG입니다. 게시글 생성 시 수정 시각에도 동시에 업데이트되어 NOT NULL로 처리합니다. |
| 삭제 시각             | deleted_at         | TIMESTAMP       | NULL       | 삭제 시간과 삭제 여부를 동시에 관리하기 위한 FLAG입니다.                                       |

### Image

| 한글컬럼명         | 영문컬럼명     | 타입         | NULL 여부 | 설명                                                                                           |
| ------------------ | ------------- | ------------ | ---------- | ---------------------------------------------------------------------------------------------- |
| 이미지 아이디(PK)   | id            | INT UNSIGNED | NOT NULL   | PK                                                                             |
| 공구 아이디(FK)     | post_id       | INT UNSIGNED | NOT NULL   | FK(Post.id) 공구글이 존재해야 이미지를 삽입할 수 있기에 FK로 설정하였습니다.              |
| 이미지 url        | url           | VARCHAR(512) | NOT NULL   | 보안 토큰이 사용된 URL은 길이가 길어질 수 있어 크기를 512로 설정하였습니다. 이미지는 AWS 버킷을 사용해 관리할 예정입니다. |
| 리사이즈 이미지 url | resized_url   | VARCHAR(512) | NULL       | 사이즈가 초과된 이미지를 리사이즈 후 저장하기 위한 컬럼입니다. AWS 버킷을 이용하여 리사이징 후 저장할 예정입니다. |
| 이미지 순서        | order_index   | INT UNSIGNED | NOT NULL   | 각 공구글 내 순서를 저장하기 위한 컬럼입니다.                                               |
| 썸네일 여부        | is_thumbnail  | TINYINT      | NOT NULL   | DEFAULT 0 각 공구글 이미지 중 썸네일로 설정할 이미지를 확인하기 위해 설정하였습니다. 썸네일인 이미지의 값은 1 입니다. |

### Role

| 한글컬럼명       | 영문컬럼명    | 타입           | NULL 여부 | 설명                                                                                                              |
| ---------------- | ------------- | -------------- | ---------- | ----------------------------------------------------------------------------------------------------------------- |
| 역할 아이디(PK)   | id            | INT UNSIGNED   | NOT NULL   | PK                                                                                                |
| 유저 아이디(FK)    | user_id       | INT UNSIGNED   | NOT NULL   | FK(User.id) 유저가 존재해야 역할을 부여할 수 있기에 FK로 설정하였습니다.                                         |
| 공구 아이디(FK)    | post_id       | INT UNSIGNED   | NOT NULL   | FK(Post.id) 공구가 존재하여야 해당 공구 내 유저의 역할을 부여할 수 있기에 FK로 설정하였습니다.                  |
| 역할명           | role          | ENUM           | NOT NULL   | (HOST, PARTICIPANT, ADMIN) 역할 부여 칼럼입니다                                                                |

### Wish

| 한글컬럼명       | 영문컬럼명    | 타입           | NULL 여부 | 설명                                                                                                            |
| ---------------- | ------------- | -------------- | ---------- | --------------------------------------------------------------------------------------------------------------- |
| 관심 아이디(PK)    | id            | INT UNSIGNED   | NOT NULL   | PK                                                                                              |
| 유저 아이디(FK)    | user_id       | INT UNSIGNED   | NOT NULL   | FK(User.id) 유저가 존재해야 관심 목록 등록을 할 수 있기에 FK로 설정하였습니다.                                   |
| 공구 아이디(FK)    | post_id       | INT UNSIGNED   | NOT NULL   | FK(User.id) 공구가 존재해야 유저의 관심 목록에 등록될 수 있기에 FK로 설정하였습니다.                            |

### Order

| 한글컬럼명       | 영문컬럼명    | 타입           | NULL 여부 | 설명                                                                                                            |
| ---------------- | ------------- | -------------- | ---------- | --------------------------------------------------------------------------------------------------------------- |
| 주문 아이디(PK)    | id            | INT UNSIGNED   | NOT NULL   | PK                                                                                              |
| 유저 아이디(FK)    | user_id       | INT UNSIGNED   | NOT NULL   | FK(User.id) 유저가 존재해야 주문을 할 수 있기에 FK로 설정하였습니다.                                             |
| 공구 아이디(FK)    | post_id       | INT UNSIGNED   | NOT NULL   | FK(User.id) 공구가 존재해야 해당 공구내 주문이 발생하기에 FK로 설정하였습니다.                                  |
| 주문 상태        | order_status  | VARCHAR(20)    | NOT NULL   | (PENDING, PAID) 주문을 넣었을 때, 주문만 넣어진 상태인지, 결제까지 완료된 상태인지를 판별하기 위한 컬럼입니다. 추후 주문 상태를 더 분리할 수도 있기에 VARCHAR(20)으로 설정했습니다. |
| 구매 개수        | quantity      | INT UNSIGNED   | NOT NULL   | 유저가 주문한 상품의 개수 입니다. 수량이기에 unsigned로 설정하였습니다.                                        |
| 주문 시각        | created_at    | TIMESTAMP      | NOT NULL   | 주문 발생 시각을 기록하기 위한 컬럼입니다.                                                                   |
| 취소 시각        | canceled_at   | TIMESTAMP      | NULL       | 취소 여부를 확인하는 flag이자 기록용 컬럼입니다.                                                              |
| 주문 확인 여부    | confimation   | TINYINT        | NOT NULL   | DEFAULT 0 주문 확인 시 1, 미확인 시 0으로 기록해 유저에게 주문 상황을 알릴 수 있도록 정보를 저장하는 칼럼입니다.        |

### Payment

| 한글컬럼명       | 영문컬럼명      | 타입           | NULL 여부 | 설명                                                                                                   |
| ---------------- | --------------- | -------------- | ---------- | ------------------------------------------------------------------------------------------------------ |
| 결제 아이디(PK)   | id              | INT UNSIGNED   | NOT NULL   | PK                                                                                                      |
| 주문 아이디(FK)    | order_id        | INT UNSIGNED   | NOT NULL   | 결제는 특정 주문의 하위 개념이므로 order_id를 FK로 연결했습니다.                                        |
| 결제 수단        | payment_method  | VARCHAR(20)    | NOT NULL   | PG사 공통 코드 길이가 20자를 넘지 않으므로 20으로 제한했습니다. |
| 결제 키          | payment_key     | VARCHAR(100)   | NOT NULL   | PG사가 발행하는 고유 식별자(예: TossPayments paymentKey, KakaoPay tid)입니다. 최대 40–50자 수준이지만 불확실성에 대비해 100자로 잡았습니다. |
| 결제 금액        | paid_amount     | INT UNSIGNED   | NOT NULL   | 원화 단위(정수)로 저장합니다.                                                                            |
| 결제 상태        | payment_status  | VARCHAR(20)    | NOT NULL   | PENDING, SUCCESS, FAILED, CANCELED의 결제 상태를 저장합니다. 확장성과 유연성을 위해 VARCHAR로 지정했습니다। |


### ChatRoom

| 한글컬럼명      | 영문컬럼명  | 타입           | NULL 여부 | 설명                                                                                       |
| --------------- | ---------- | -------------- | --------- | ------------------------------------------------------------------------------------------ |
| 채팅방 아이디(PK) | id         | INT UNSIGNED   | NOT NULL  | PK                                                                                         |
| 공구 아이디(FK)  | post_id    | INT UNSIGNED   | NOT NULL  | 게시글 기반 채팅방을 지원하기 위해 post_id를 FK로 지정했습니다.                              |
| 채팅방 유형      | type       | VARCHAR(20)    | NOT NULL  | ('게시글', '주문')으로 분류됩니다.                                                         |
| 참가 인원        | participants_count | INT UNSIGNED | NOT NULL  | 해당 채팅방에 참여한 인원 수를 기록합니다. 초기값 0을 포함하여 INT UNSIGNED로 설정하였습니다. |
| 생성 시각        | created_at | TIMESTAMP      | NOT NULL  | 채팅방이 생성된 시각을 기록합니다. 삭제되지 않기 때문에 별도의 삭제 시각은 기록하지 않습니다. |

### ChatParticipant

| 한글컬럼명        | 영문컬럼명     | 타입           | NULL 여부 | 설명                                                                                                                |
| ----------------- | ------------- | -------------- | --------- | ------------------------------------------------------------------------------------------------------------------- |
| 참가자 아이디(PK) | id            | INT UNSIGNED   | NOT NULL  | PK                                                                                                                   |
| 채팅방 아이디(FK) | chat_room_id  | INT UNSIGNED   | NOT NULL  | chat_room_id와 user_id를 복합 유니크로 설정하여 한 사용자가 같은 방에 중복 참여하지 못하도록 제약할 예정입니다.         |
| 유저 아이디(FK)    | user_id       | INT UNSIGNED   | NOT NULL  | chat_room_id와 user_id를 복합 유니크로 설정하여 한 사용자가 같은 방에 중복 참여하지 못하도록 제약할 예정입니다.         |

### ChatMessage

| 한글컬럼명       | 영문컬럼명     | 타입           | NULL 여부 | 설명                                                                                                               |
| ---------------- | ------------- | -------------- | --------- | ------------------------------------------------------------------------------------------------------------------ |
| 메시지 아이디(PK) | id            | INT UNSIGNED   | NOT NULL  | PK                                                                                                                  |
| 작성자 아이디(FK) | participant_id | INT UNSIGNED  | NOT NULL  | 유저가 아닌 참가자 엔티티를 참조하기 위해 participant_id를 FK로 지정했습니다.                                          |
| 채팅방 아이디(FK) | chat_room_id  | INT UNSIGNED   | NOT NULL  | 특정 채팅방별로 메시지를 분리해야 하기 때문에 chat_room_id를 FK로 지정했습니다.                                          |
| 메시지 내용      | content       | VARCHAR(3000)  | NOT NULL  | 한글, 이모티콘, 영문 등을 다양하게 포함할 수도 있어 여유를 3000자로 두었습니다                                    |
| 읽은 인원        | view_count    | INT UNSIGNED   | NOT NULL  | 채팅방에 참가한 인원의 메시지 읽음 여부를 반영하는 컬럼입니다. 최소 0이상이기 때문에 INT UNSIGNED로 지정하였습니다. |
| 보낸 시각        | created_at    | TIMESTAMP      | NOT NULL  | 메시지의 전송 시각을 기록합니다.                                                                                    |

### MessageRead

| 한글컬럼명       | 영문컬럼명     | 타입           | NULL 여부 | 설명                                                                                                          |
| ---------------- | ------------- | -------------- | --------- | ------------------------------------------------------------------------------------------------------------- |
| 읽음 여부 아이디(PK) | id        | INT UNSIGNED   | NOT NULL  | PK                                                                                                             |
| 참가자 아이디(FK)    | participant_id | INT UNSIGNED | NOT NULL  | participant_id와 message_id를 복합 유니크로 설정하여 메시지 읽음 여부를 중복되지 않게 관리할 예정입니다.       |
| 메시지 아이디(FK)    | message_id | INT UNSIGNED  | NOT NULL  | participant_id와 message_id를 복합 유니크로 설정하여 메시지 읽음 여부를 중복되지 않게 관리할 예정입니다.       |
| 읽은 시각          | read_at      | TIMESTAMP      | NULL      | 사용자가 특정 메시지를 읽은 시각을 기록합니다.                                                                   |
