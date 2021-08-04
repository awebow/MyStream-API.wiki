# 채널 정보 조회
## Request
```
GET /channels/<채널 ID>
```

## Response
### Status code
|코드|설명|
|---|---|
|200|성공|
|404|해당 채널이 존재하지 않음|
|500|서버 오류|
### Body(성공 시)
```
{
    "id": "<채널 ID>",
    "name": "<채널 이름>",
    "description": "<채널 설명>",
    "picture": "<프로필 이미지 주소|nullable>",
    "subscribers": <구독자 수: number>,
    "videos": <동영상 수: number>,
    "created_at": "<채널 개설 일시(RFC 3339)>",
    "deactivated_at": "<비활성화 일시(RFC 3339)|nullable>"
}
```

# 채널 목록 조회
## Request
```
GET /channels?query=<검색 키워드|optional>&pagination=<페이지네이션 토큰|optional>&limit=<최대 결과 개수|optional(default=20)>
```

## Response
### Status code
|코드|설명|
|---|---|
|200|성공|
|400|요청 데이터에 문제가 있음|
|500|서버 오류|
### Body(성공 시)
```
{
    "pagination": "<페이지네이션 토큰|nullable>",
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

# 채널 생성
## Request
```
POST /channels
```
### Header
```
Authorization: Bearer <인증 토큰>
Content-Type: json
```
### Body
```
{
    "name": "<채널 이름(최대 100자)>",
    "description": "<채널 설명>"
}
```

## Response
### Status code
|코드|설명|
|---|---|
|200|성공|
|401|사용자 인증 실패|
|403|채널을 생성할 권한이 없음|
|500|서버 오류|
### Body(성공 시)
```
{
    "id": "<채널 ID>"
}
```

# 채널 프로필 이미지 변경
## Request
```
PUT /channels/<채널 ID>/picture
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
|403|해당 채널에 대한 권한이 없음|
|404|해당 채널이 존재하지 않음|
|500|서버 오류|
### Body(성공 시)
```
{
    "id": "<채널 ID>",
    "name": "<채널 이름>",
    "description": "<채널 설명>",
    "picture": "<프로필 이미지 주소|nullable>",
    "subscribers": <구독자 수: number>,
    "videos": <동영상 수: number>,
    "created_at": "<채널 개설 일시(RFC 3339)>",
    "deactivated_at": "<비활성화 일시(RFC 3339)|nullable>"
}
```

# 채널 권한 조회
## Request
```
GET /channels/<채널 ID>/permissions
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
    "ownership": <채널 소유 여부: boolean>
}
```

# 구독 채널 목록 조회
## Request
```
GET /channels/subscribed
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
    "pagination": "<페이지네이션 토큰|nullable>",
    "data": [
        {
            "id": "<채널 ID>",
            "name": "<채널 이름>",
            "description": "<채널 설명>",
            "picture": "<프로필 이미지 주소|nullable>",
            "subscribers": <구독자 수: integer>,
            "videos": <동영상 수: integer>,
            "created_at": "<채널 개설 일시(RFC 3339)>",
            "deactivated_at": "<비활성화 일시(RFC 3339)|nullable>"
        },
        ...
    ]
}
```

# 채널의 동영상 목록 조회
## Request
```
GET /channels/<채널 ID>/videos?pagination=<페이지네이션 토큰|optional>?limit=<최대 결과 개수|optional>
```
## Response
### Status code
|코드|설명|
|---|---|
|200|성공|
|404|해당 채널이 존재하지 않음|
|500|서버 오류|
### Body(성공 시)
```
{
    "pagination": "<페이지네이션 토큰|nullable>",
    "data": [
        {
            "id": "<동영상 ID>",
            "channel_id": "<채널 ID>",
            "title": "<동영상 제목>",
            "description": "<동영상 설명>",
            "duration": <동영상 길이(초): float>,
            "status": "<동영상 상태: 'ACTIVE' / 'ENCODING' / 'INACTIVE'>",
            "likes": <좋아요 수: integer>,
            "dislikes": <싫어요 수: integer>,
            "posted_at": "<게시 일시(RFC 3339)|nullable>",
            "updated_at": "<최근 수정 일시(RFC 3339)>",
            "deactivated_at": "<비활성화 일시(RFC 3339)|nullable>"
        },
        ...
    ]
}
```

# 채널 구독 정보 조회
## Request
```
GET /channels/<채널 ID>/subscriptions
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
|404|해당 채널이 존재하지 않음|
|500|서버 오류|
### Body(성공 시)
```
{
    "subscribed": <나의 채널 구독 여부: boolean>,
    "subscribers": <채널 구독자 수: integer>
}
```

# 채널 구독
## Request
```
POST /channels/<채널 ID>/subscriptions
```
### Header
```
Authorization: Bearer <인증 토큰>
```
## Reponse
### Status code
|코드|설명|
|---|---|
|200|성공|
|401|사용자 인증 실패|
|404|해당 채널이 존재하지 않음|
|409|이미 구독함|
|500|서버 오류|
### Body(성공 시)
```
{
    "subscribed": <나의 채널 구독 여부: boolean>,
    "subscribers": <채널 구독자 수: integer>
}
```

# 채널 구독 해제
```
DELETE /channels/<채널 ID>/subscriptions
```
### Header
```
Authorization: Bearer <인증 토큰>
```
## Reponse
### Status code
|코드|설명|
|---|---|
|200|성공|
|401|사용자 인증 실패|
|409|구독 정보가 존재하지 않음|
|500|서버 오류|
### Body(성공 시)
```
{
    "subscribed": <나의 채널 구독 여부: boolean>,
    "subscribers": <채널 구독자 수: integer>
}
```