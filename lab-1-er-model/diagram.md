```mermaid
erDiagram

    USER {
        string id PK
        string email
        string phone
        string name
        boolean vip_status
    }

    MOVIE {
        string id PK
        string title
        int duration_minutes
        string age_rating
    }

    GENRE {
        string id PK
        string name
    }

    HALL {
        string id PK
        string name
        int capacity
    }

    SCREENING {
        string id PK
        string movie_id FK
        string hall_id FK
        datetime start_time
        decimal price
    }

    SEAT {
        string id PK
        string hall_id FK
        int seat_row
        int seat_number
    }

    ORDER {
        string id PK
        string user_id FK
        string screening_id FK
        string status
        decimal amount
        datetime payment_deadline
    }

    ORDER_SEAT {
        string id PK
        string order_id FK
        string seat_id FK
        string status
    }

    PAYMENT {
        string id PK
        string order_id FK
        string status
    }

    SUPPORT_CASE {
        string id PK
        string payment_id FK
    }

    TICKET {
        string id PK
        string order_seat_id FK
        string qr_code
        string status
    }

    MOVIE }o--o{ GENRE : has
    MOVIE ||--o{ SCREENING : has
    HALL ||--o{ SCREENING : hosts

    HALL ||--o{ SEAT : contains
    USER ||--o{ ORDER : places
    SCREENING ||--o{ ORDER : booked_for
    ORDER ||--o{ ORDER_SEAT : reserves
    SEAT ||--o{ ORDER_SEAT : selected_in

    ORDER ||--o{ PAYMENT : has_attempts
    PAYMENT ||--o| SUPPORT_CASE : escalates_to
    ORDER_SEAT ||--o| TICKET : issues
```
