<p style="margin:10px 0 0 10px; font-weight:bold">1. 로그인</p>
<details>
<summary style="margin:10px 0 0 20px">1. 아이디 / 패스워드 로그인, POST, /api/account/login/pw</summary>
<div markdown="1"style="margin:10px 0 0 30px">

| Method | URL                   |
| ------ | --------------------- |
| POST   | /api/account/login/pw |

- `memberId`를 리턴하고 memberId 자동로그인 시 필요합니다.
- `jwtAccessToken`, `sessionId`를 리턴하고 모든 계정생성 및 로그인을 제외한
  모든 요청에 필요합니다.

Request Body:

```json
{
  "providerId": "Test1"
}
```

Response Body:

```json
{
  "memberId": "8d42643f-dfec-4140-bdd9-6a",
  "nickname": "null",
  "email": "test@email.com",
  "jwtAccessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJz ...이하생략...",
  "sessionId": "9e42643f-dfec-4140-bdd9-7y",
  "avatarIndex": null,
  "gender": null,
  "error": 200
}
```