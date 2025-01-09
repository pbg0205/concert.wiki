## [1] 토큰 발급 (Token Issuance)

### (1) Request

```
POST /api/queue/token/issue

Content-Type: application/json

{
   "userId" : "123"
}
```

### (2) Response Success - 정상 성공

```
200 OK

Content-Type: application/json

{
   "result" : "SUCCESS",
   "data" : {
      "token" : "token-uuid", // uuid
      "waitingPosition" : 10
   }
}
```

### (3) Response Fail - 사용자 미존재

```
400 Bad Request

Content-Type: application/json

{
   "result" : "ERROR"
   "code" : "ERROR_USER01"
   "message" : "사용자가 존재하지 않습니다"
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

### (3) Response Fail - 예약 대기 사용자

```
400 Bad Request

Content-Type: application/json

{
   "result" : "ERROR"
   "code" : "ERROR_TOKEN02"
   "message" : "활성화 토큰이 아닙니다."
}
```

### (4) Response Fail - 토큰 만료 사용자

```
400 Bad Request

Content-Type: application/json

{
   "result" : "ERROR"
   "code" : "ERROR_TOKEN01"
   "message" : "토큰이 만료되었습니다. 토큰을 재발급 받아야 합니다."
}
```

<br>

## [3] 예약 가능 날짜 좌석 조회

### (1) Request

```
GET /api/concert/{concert-schedule-id}/seats   (concert-date format : yyyy-MM-dd)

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

### (3) Response Fail - 예약 대기 사용자

```
400 Bad Request

Content-Type: application/json

{
   "result" : "ERROR"
   "code" : "ERROR_TOKEN02"
   "message" : "활성화 토큰이 아닙니다."
}
```

### (4) Response Fail - 토큰 만료 사용자

```
400 Bad Request

Content-Type: application/json

{
   "result" : "ERROR"
   "code" : "ERROR_TOKEN01"
   "message" : "토큰이 만료되었습니다. 토큰을 재발급 받아야 합니다."
}
```

## [4] 좌석 예약

### (1) Request

```
POST /api/concert/seats/reservation

Content-Type: application/json
QUEUE-TOKEN: <queue-token-id>

{
   "token" : "token-uuid",
   "date" : "2025-01-15",
   "seat" : 40
}
```

### (2) Response Success - 정상 성공

```
200 OK

Content-Type: application/json

{
   "result" : "SUCCESS",
   "data" : {
      "reservation-id" : "reservation-uuid",
      "payment-key" : "payment-uuid",
      "date" : "2025-01-05"
      "seat" : 40
   }
}
```

### (3) Response Fail - 예약 대기 사용자

```
400 Bad Request

Content-Type: application/json

{
   "result" : "ERROR"
   "code" : "ERROR_QUEUE01"
   "message" : "예약 대기 중인 사용자입니다."
}
```

### (4) Response Fail - 토큰 만료 사용자

```
400 Bad Request

Content-Type: application/json

{
   "result" : "ERROR"
   "code" : "ERROR_TOKEN01"
   "message" : "토큰이 만료되었습니다. 토큰을 재발급 받아야 합니다."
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

### (3) Response Fail - 예약 대기 사용자

```
400 Bad Request

Content-Type: application/json

400 Bad Request

Content-Type: application/json

{
   "result" : "ERROR"
   "code" : "ERROR_USER01"
   "message" : "사용자가 존재하지 않습니다"
}
```

### (4) Response Fail - 음수 포인트 충전

```
400 Bad Request

Content-Type: application/json

{
   "result" : "ERROR"
   "code" : "ERROR_POINT01"
   "message" : "충전 포인트는 음수일 수 없습니다."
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
   "result" : "ERROR"
   "code" : "ERROR_USER01"
   "message" : "사용자가 존재하지 않습니다"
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
   "result" : "SUCCESS",
   "data" : {
      "seat" : 40,
      "reservationId" : "reservation-id"
      }   
   }
}
```

### (3) Response Fail - 결제 키 미존재

```
400 Bad Request

Content-Type: application/json

{
   "result" : "ERROR"
   "code" : "ERROR_PAYMENT01"
   "message" : "켤제 키가 존재하지 않습니다"
}
```

### (4) Response Fail - 사용자 포인트 부족

```
400 Bad Request

Content-Type: application/json

{
   "result" : "ERROR"
   "code" : "ERROR_PAYMENT02"
   "message" : "결제를 위한 사용자 포인트가 부족합니다."
}
```

### (5) Response Fail - 토큰 만료 사용자

```
400 Bad Request

Content-Type: application/json

{
   "result" : "ERROR"
   "code" : "ERROR_TOKEN01"
   "message" : "토큰이 만료되었습니다. 토큰을 재발급 받아야 합니다."
}
```
