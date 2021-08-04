MyStream의 API 명세 설명입니다.
MyStream의 API는 [User API](https://github.com/awebow/MyStream-API/wiki/User-API), [Channel API](https://github.com/awebow/MyStream-API/wiki/Channel-API), [Video API](https://github.com/awebow/MyStream-API/wiki/Video-API)로 구분됩니다.

# 참고사항
## 페이지네이션과 최대 결과수 제한
페이지네이션을 지원하는 API에서 `limit` 쿼리 파라미터를 입력하면 최대 결과수를 제한할 수 있다. 미입력시 기본값은 20이다.

예를 들어 15개의 동영상 `동영상 1`\~`동영상 15`이 있다고 하자.
이 때, 동영상 목록 조회 API를 다음과 같이 `동영상 1`\~`동영상 10`, `동영상 11`\~`동영상 15`로 나누어 요청할 수 있다.

**Request**
```
GET /videos?limit=10
```

**Response**
```js
{
    "pagination": "01FBA60W07P83J4CQBGHYQHH6R",
    "data": [
        ... // 동영상 1~10
    ]
}
```

**Request**
```
GET /videos?limit=10&pagination=01FBA60W07P83J4CQBGHYQHH6R
```
이전 응답에서 받은 페이지네이션 토큰을 입력한다.

**Response**
```js
{
    "pagination": null,
    "data": [
        ... // 동영상 11~15
    ]
}
```