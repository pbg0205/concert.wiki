## 물리 ERD_ver.20250105

```mermaid
erDiagram
    USER ||--|| USER_BALANCE : has
    CONCERT ||--o{ CONCERT_SCHEDULE: has
    CONCERT_SCHEDULE ||--o{ CONCERT_SEAT: has
    RESERVATION|o--||CONCERT_SEAT: reserve
    RESERVATION||--o{RESERVATION_HISTORY: history
    RESERVATION||--||PAYMENT: payment
    PAYMENT||--o{ PAYMENTS_HISTORY: history
    
    USER {
        bigint id PK
        varchar(100) name
        binary(16) alt_id
        bigint created_at
        bigint modified_at
    }

   USER_BALANCE {
      bigint id PK
      bigint user_id
      bigint point
       bigint created_at
       bigint modified_at
   }
    
    CONCERT {
        bigint id PK
        varchar(300) name
        bigint created_at
        bigint modified_at
    }
    
    CONCERT_SCHEDULE {
        bigint id PK
        bigint start_time
        bigint end_time
        bigint concert_id
        bigint created_at
        bigint modified_at
    }
    
    CONCERT_SEAT {
        bigint id PK
        bigint schedule_id
        bigint seat_number
        bigint price
        varchar(50) status
        bigint created_at
        bigint modified_at
    }
    
    RESERVATION {
        binary(16) id PK
        varchar(50) status
        bigint user_id
        bigint seat_id
        bigint created_at
        bigint modified_at
    }
    
    RESERVATION_HISTORY {
        bigint id PK
        varchar(50) status
        binary(16) reservation_id
        bigint created_at
        bigint modified_at
    }
    
    PAYMENT {
        bigint id PK
        varchar(50) status
        binary(16) alt_id
        bigint reservation_id
        bigint created_at
        bigint modified_at
    }

    PAYMENTS_HISTORY {
        bigint id PK
        varchar(50) status
        bigint payment_id
        bigint created_at
        bigint modified_at
    }

    QUEUE_TOKEN {
        bigint id PK
        varchar(256) token_id
        bigint user_id
        varchar(50) status
        bigint expired_at 
    }
```
