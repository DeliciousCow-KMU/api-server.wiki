# API 1: 학부 공지사항 조회

### API Information
- **Host:** `1zi1pnd5vb.execute-api.ap-northeast-2.amazonaws.com`
- **Scheme:** `https`
- **Endpoint:** `/dev/service`
- **Description:** KMULife Service API

### Request
```http
POST /dev/service HTTP/1.1
Content-Type: application/json

{"api_id": 1, "department": ""}
```

| field | type | is_required | description |
| :---: | :--: | :---------: | ----------- |
| `api_id` | number | true | `1` |
| `department` | string | true | 학부명 |


### Response (Success)
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "data": [
        {
            "title": "",
            "url": ""
        }
    ]
}
```

| field | type | description |
| :---: | :--: | ----------- |
| `title` | string | 공지사항 제목 |
| `url` | string | 공지사항 링크 |


### Response (failed)
- **HTTP 400:** 요청이 잘못되었습니다. (필수 필드 누락 또는 `application/json` 형식으로 보내지 않음)
- **HTTP 401:** 인증에 실패했습니다. (KTIS 로그인 실패. 계정정보 불일치)
- **HTTP 404:** API를 찾을 수 없습니다 (유효하지 않은 `api_id`)
- **HTTP 500:** 서버 내부 오류가 발생했습니다. (알 수 없는 오류)
