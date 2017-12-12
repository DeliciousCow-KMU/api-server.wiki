### API Information
- **Host:** `1zi1pnd5vb.execute-api.ap-northeast-2.amazonaws.com`
- **Scheme:** `https`
- **Endpoint:** `/dev/auth`
- **Description:** KTIS 로그인 API

### Request
```http
POST /dev/auth HTTP/1.1
Content-Type: application/json

{"user_id": "", "passwd": ""}
```

| field | type | is_required | description |
| :---: | :--: | :---------: | ----------- |
| `user_id` | string | true | KTIS ID |
| `passwd` | string | true | KTIS Password |

- Request Sample Code: https://github.com/DeliciousCow-KMU/api-server/tree/master/cow-ktisAuth/sample/request


### Response (Success)
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "user_id": "",
    "name": "",
    "college": "",
    "department": ""
}
```

| field | type | description |
| :---: | :--: | ----------- |
| `user_id` | string | KTIS ID |
| `name` | string | 이름 |
| `college` | string | 소속 단과대학 |
| `department` | string | 소속 학부 |


### Response (failed)
- **HTTP 400:** 요청이 잘못되었습니다. (필수 필드 누락 또는 `application/json` 형식으로 보내지 않음)
- **HTTP 401:** 인증에 실패했습니다. (KTIS 로그인 실패. 계정정보 불일치)
- **HTTP 500:** 서버 내부 오류가 발생했습니다. (알 수 없는 오류)
