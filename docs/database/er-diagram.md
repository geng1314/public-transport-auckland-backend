# Database Design

## Initial ER Diagram

```mermaid
erDiagram

    ROUTE ||--o{ TRIP : contains
    ROUTE ||--o{ ROUTE_STOP : has
    STOP ||--o{ ROUTE_STOP : contains
    TRIP ||--o{ VEHICLE_POSITION : tracks

    ROUTE {
        bigint id PK
        varchar route_code
        varchar route_name
        varchar transport_type
        boolean active
    }

    TRIP {
        bigint id PK
        bigint route_id FK
        varchar direction
        timestamp start_time
        timestamp end_time
    }

    STOP {
        bigint id PK
        varchar stop_code
        varchar name
        decimal latitude
        decimal longitude
    }

    ROUTE_STOP {
        bigint route_id FK
        bigint stop_id FK
        integer stop_sequence
    }

    VEHICLE_POSITION {
        bigint id PK
        bigint trip_id FK
        decimal latitude
        decimal longitude
        timestamp recorded_at
    }

