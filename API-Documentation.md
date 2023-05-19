아래의 내용은 단순한 샘플일 뿐 확정된 것이 아닙니다. 추후 상의에 따라 API 문서가 변경될 수 있습니다. (향후 Spring REST Docs나 Swagger로 대체될 수 있음)

# 1. 이체 생성 API

## 요청

```http
POST /api/transfers
```

### Headers

```
Authorization: Bearer {token}
Content-Type: application/json
```

### Body

```json
{
  "senderAccountId": "계좌 ID",
  "receiverAccountId": "수신자 계좌 ID",
  "amount": "이체 금액"
}
```

## 응답

### Success (HTTP Status Code: 201)

```json
{
  "transferId": "이체 ID",
  "status": "이체 상태"
}
```

### Error (HTTP Status Code: 400, 401, 403, 500)

```json
{
  "code": "에러 코드",
  "message": "에러 메시지"
}
```

# 2. 이체 조회 API

## 요청

```http
GET /api/transfers/{transferId}
```

### Headers

```
Authorization: Bearer {token}
```

## 응답

### Success (HTTP Status Code: 200)

```json
{
  "transferId": "이체 ID",
  "status": "이체 상태",
  "senderAccountId": "송신자 계좌 ID",
  "receiverAccountId": "수신자 계좌 ID",
  "amount": "이체 금액"
}
```

### Error (HTTP Status Code: 400, 401, 403, 404, 500)

```json
{
  "code": "에러 코드",
  "message": "에러 메시지"
}
```