## [1] 토큰 발급 (Token Issuance)

### (1) Request

```
POST /api/queue/token/issue

Content-Type: application/json

{
    "userId":"0194411f-8b49-7d07-8154-2db648d82990"
}
```

### (2) Response Success - 정상 성공

```
200 OK

Content-Type: application/json

{
  "result": "SUCCESS",
  "data": {
    "token": "01944127-f6ce-7130-9de8-1b39b67c24ce",
    "position": 3
  },
  "error": null
}
```

### (3) Response Fail - 사용자 미존재

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_USER04",
      "message": "유저를 찾을 수 없습니다",
      "data": null
   }
}
```

<br>

## [2] 예약 가능 날짜 조회

### (1) Request

```
GET /api/concert/{concert-id}/available-dates?page=1

Content-Type: application/json
QUEUE-TOKEN: <queue-token-id>
```

### (2) Response Success - 정상 성공

```
200 OK

Content-Type: application/json

{
  "result": "SUCCESS",
  "data": [
    {
      "concertScheduleId": 1,
      "availableDate": "2025-01-08"
    },
    {
      "concertScheduleId": 2,
      "availableDate": "2025-01-09"
    },
    {
      "concertScheduleId": 3,
      "availableDate": "2025-01-10"
    },
    {
      "concertScheduleId": 4,
      "availableDate": "2025-01-11"
    },
    {
      "concertScheduleId": 5,
      "availableDate": "2025-01-12"
    }],
  "error": null
}
```

### (3) Response Fail - 콘서트가 없는 경우

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_CONCERT03",
      "message": "콘서트를 조회할 수 없습니다.",
      "data": null
   }
}
```


### (4) Response Fail - 토큰 미존재 사용자

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_TOKEN01",
      "message": "토큰이 존재하지 않습니다.",
      "data": null
   }
}
```

### (5) Response Fail - 유효하지 않은 토큰

```
{
  "result": "ERROR",
  "data": null,
  "error": {
    "code": "ERROR_TOKEN02",
    "message": "활성화 토큰이 아닙니다.",
    "data": null
  }
}
```

<br>

## [3] 예약 가능 날짜 좌석 조회

### (1) Request

```
GET /api/concert/{concert-schedule-id}/seats?page=1

Content-Type: application/json
QUEUE-TOKEN: <queue-token-id>
```

### (2) Response Success - 정상 성공

```
200 OK

Content-Type: application/json

{
  "date": "2025-01-30",
  "availableSeats": [
    {
      "id": 1,
      "seatNumber": 1
    },
    {
      "id": 2,
      "seatNumber": 2
    },
    {
      "id": 3,
      "seatNumber": 3
    }
  ],
  "error": null
}
```

### (3) Response Fail - 콘서트 일정이 없는 경우

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_CONCERT04",
      "message": "콘서트 일정을 조회할 수 없습니다.",
      "data": null
   }
}
```

### (4) Response Fail - 토큰 미존재 사용자

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_TOKEN01",
      "message": "토큰이 존재하지 않습니다.",
      "data": null
   }
}
```

### (5) Response Fail - 유효하지 않은 토큰

```
{
  "result": "ERROR",
  "data": null,
  "error": {
    "code": "ERROR_TOKEN02",
    "message": "활성화 토큰이 아닙니다.",
    "data": null
  }
}
```

## [4] 좌석 예약

### (1) Request

```
POST /api/concert/seats/reservation

Content-Type: application/json
QUEUE-TOKEN: <queue-token-id>

{
    "seatId" : 1
}
```

### (2) Response Success - 정상 성공

```
200 OK

Content-Type: application/json

{
   "result": "SUCCESS",
   "data": {
      "reservationId": "01944ab8-9243-709d-b15d-4bc69669f73b",
      "paymentId": "01944ab8-cd15-76f9-8c3e-245a4507f471"
   },
   "error": null
}
```

### (3) Response Fail - 콘서트 좌석이 없는 경우

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_CONCERT05",
      "message": "콘서트 좌석을 조회할 수 없습니다.",
      "data": null
   }
}
```

### (4) Response Fail - 콘서트 좌석이 점유된 경우

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_RESERVATION01",
      "message": "해당 좌석은 점유되어 있습니다",
      "data": null
   }
}
```

### (5) Response Fail - 토큰 미존재 사용자

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_TOKEN01",
      "message": "토큰이 존재하지 않습니다.",
      "data": null
   }
}
```

### (6) Response Fail - 유효하지 않은 토큰

```
{
  "result": "ERROR",
  "data": null,
  "error": {
    "code": "ERROR_TOKEN02",
    "message": "활성화 토큰이 아닙니다.",
    "data": null
  }
}
```

## [5] 사용자 포인트 충전

### (1) Request

```
POST /api/users/balance/recharge

Content-Type: application/json

{
   "userId" : "user-uuid",
   "point" : "10000"
}
```

### (2) Response Success - 정상 성공

```
200 OK

Content-Type: application/json

{
   "result" : "SUCCESS",
   "data" : {
      "balance" : 110000
   }
}
```

### (3) Response Fail - 사용자가 없는 경우

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_USER04",
      "message": "유저를 찾을 수 없습니다",
      "data": null
   }
}
```

### (4) Response Fail - 음수 포인트 충전

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_USER06",
      "message": "충전 포인트는 음수일 수 없습니다.",
      "data": null
   }
}
```

<br>

## (6) 사용자 포인트 조회

### (1) Request

```
GET /api/users/{user-id}/balance

Content-Type: application/json
```

### (2) Response Success - 정상 성공

```
200 OK

Content-Type: application/json

{
   "result" : "SUCCESS",
   "data" : {
      "balance" : 110000
   }
}
```


### (3) Response Fail - 사용자 미존재

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_USER04",
      "message": "유저를 찾을 수 없습니다",
      "data": null
   }
}
```

<br>

## [7] 결제 요청

### (1) Request

```
POST /api/payments

Content-Type: application/json
QUEUE-TOKEN: <queue-token-id>

{
   "payment-key" : "payment-uuid"
}
```

### (2) Response Success - 정상 성공

```
200 OK

Content-Type: application/json

{
   "result": "SUCCESS",
   "data": {
      "reservationId": "01944c18-83d4-7969-b03e-4157c54a4249"
   },
   "error": null
}
```

### (3) Response Fail - 결제 키 미존재

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_PAYMENT01",
      "message": "결제 키를 찾을 수 없습니다",
      "data": null
   }
}
```

### (4) Response Fail - 예약 취소 상태에서 재요청

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_RESERVATION02",
      "message": "해당 예약은 취소 되었습니다.",
      "data": null
   }
}
```

### (5) Response Fail - 예약 완료 상태에서 재요청

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_RESERVATION03",
      "message": "해당 예약은 이미 예약 되었습니다.",
      "data": null
   }
}
```

### (6) Response Fail - 결제 취소 상태에서 재요청

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_PAYMENT02",
      "message": "결제가 취소된 상태 입니다.",
      "data": null
   }
}
```

### (7) Response Fail - 결제 완료 상태에서 재요청

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_PAYMENT03",
      "message": "결제가 이미 완료된 상태입니다.",
      "data": null
   }
}
```

### (8) Response Fail - 사용자 포인트 부족

```
400 Bad Request

Content-Type: application/json

{
   "result": "ERROR",
   "data": null,
   "error": {
      "code": "ERROR_USER07",
      "message": "유저 잔고가 부족합니다.",
      "data": null
   }
}
```
