# 사용자 생성(회원가입)
## Request
```
POST /users
```
### Header
```
Content-Type: application/json
```
### Body
```
{
    "email": "<사용자 E-mail(최대 255자)>",
    "password": "<비밀번호(8~255자)>",
    "name": "<사용자 이름(최대 64자)>"
}
```

## Response
### Status code
|코드|설명|
|---|---|
|200|성공|
|400|요청 데이터에 문제가 있음|
|409|입력한 E-mail이 이미 존재함|
|500|서버 오류|

### Body(성공 시)
```
{
    "id": "<사용자 ID>"
}
```

# 인증 토큰 생성(로그인)
## Request
```
POST /users/tokens
```
### Body
```
{
    "email": "<사용자 E-mail>",
    "password": "<비밀번호: string>"
}
```

## Response
### Status code
|코드|설명|
|---|---|
|200|성공|
|400|요청 데이터에 문제가 있음|
|401|로그인 실패(E-mail 또는 비밀번호 오류)|
|500|서버 오류|

### Body(성공 시)
```
{
    "token": "<인증 토큰>"
}
```

# 사용자 정보 조회
## Request
```
GET /users/<사용자 ID>
```

## Response
|코드|설명|
|---|---|
|200|성공|
|404|해당 사용자가 존재하지 않음|
|500|서버 오류|

### Body(성공 시)
```
{
    "id": "<사용자 ID>",
    "name": "<사용자 이름>"
}
```

# 내 정보 조회
## Request
```
GET /users/me
```
### Header
```
Authorization: Bearer <인증 토큰>
```

## Response
### Status code
|코드|설명|
|---|---|
|200|성공|
|401|사용자 인증 실패|
|500|서버 오류|

### Body(성공 시)
```
{
    "id": "<사용자 ID>",
    "email": "<사용자 E-mail>",
    "name": "<사용자 이름>",
    "registered_at": "<가입 일시(RFC 3339)>",
    "deactivated_at": "<비활성화 일시(RFC 3339)>"
}
```

# 내 정보 수정
## Request
```
PUT /users/me
```
### Header
```
Authorization: Bearer <인증 토큰>
Content-Type: application/json
```
### Body
```
{
    "current_pw": "<현재 비밀번호|optional(비밀번호 변경 시 필수)>",
    "password": "<새 비밀번호(8~255자)|optional(비밀번호 변경 시 필수)>",
    "name": "<사용자 이름|optional>"
}
```

## Response
### Status code
|코드|설명|
|---|---|
|204|성공|
|400|요청 데이터에 문제가 있음|
|401|사용자 인증 실패 또는 잘못된 현재 비밀번호|
|500|서버 오류|

### Body(성공 시)
없음

# E-mail 조회
## Request
```
GET /users/emails/<E-mail>
```

## Response
### Status code
|코드|설명|
|---|---|
|200|성공|
|404|해당 E-mail의 사용자가 존재하지 않음|
|500|서버 오류|

### Body(성공 시)
```
{
    "email": "<해당 E-mail>"
}
```

# 내 채널 목록 조회
## Request
```
GET /users/me/channels?pagination=<페이지네이션 토큰|optional>
```
### Header
```
Authorization: Bearer <인증 토큰>
```

## Response
### Status code
|코드|설명|
|---|---|
|200|성공|
|400|요청 데이터에 문제가 있음|
|401|사용자 인증 실패|
|500|서버 오류|

### Body(성공 시)
```
{
    "pagination": "<페이지네이션 토큰>",
    "data": [
        {
            "id": "<채널 ID>",
            "name": "<채널 이름>",
            "description": "<채널 설명>",
            "picture": "<프로필 이미지 주소|nullable>",
            "subscribers": <구독자 수: number>,
            "videos": <동영상 수: number>,
            "created_at": "<채널 개설 일시(RFC 3339)>",
            "deactivated_at": "<비활성화 일시(RFC 3339)|nullable>"
        },
        ...
    ]
}
```

# 프로필 이미지 변경
## Request
```
PUT /users/me/picture
```
### Header
```
Authorization: Bearer <인증 토큰>
Content-Type: multipart/form-data
```
### Body
|필드|유형|설명|
|--|--|--|
|file|file|프로필 이미지 파일|

## Response
### Status code
|코드|설명|
|---|---|
|200|성공|
|401|사용자 인증 실패|
|500|서버 오류|

### Body(성공 시)
```
{
    "id": "<사용자 ID>",
    "email": "<사용자 E-mail>",
    "name": "<사용자 이름>",
    "registered_at": "<가입 일시(RFC 3339)>",
    "deactivated_at": "<비활성화 일시(RFC 3339|nullable>"
}
```