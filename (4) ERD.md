## 물리 ERD_ver.20250110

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
        varchar(20) status
        bigint created_at
        bigint modified_at
    }
    
    RESERVATION {
        bigint id PK
        binary(16) alt_id
        varchar(20) status
        bigint user_id
        bigint seat_id
        bigint created_at
        bigint modified_at
    }
    
    RESERVATION_HISTORY {
        bigint id PK
        bigint reservation_id
        varchar(20) status
        bigint created_at
        bigint modified_at
    }
    
    PAYMENT {
        bigint id PK
        binary(16) alt_id
        varchar(20) status
        bigint reservation_id
        bigint created_at
        bigint modified_at
    }

    PAYMENTS_HISTORY {
        bigint id PK
        bigint payment_id
        varchar(20) status
        bigint created_at
        bigint modified_at
    }

    QUEUE_TOKEN {
        bigint id PK
        binary(16) token_id
        bigint user_id
        varchar(20) status
        bigint expired_at 
    }
```
