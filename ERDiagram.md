# Hotel Reservation Management System

## Entity-Relationship Diagram

```mermaid
erDiagram
    direction TB

    Guests ||--o{ Reservations : "makes"
    RoomTypes ||--o{ Rooms : "categorizes"
    Rooms ||--o{ Reservations : "assigned to"
    Reservations ||--o{ Payments : "receives"

    Guests {
        int GuestID PK "AUTO_INCREMENT"
        varchar FirstName "NOT NULL"
        varchar LastName "NOT NULL"
        varchar Email UK "NOT NULL"
        varchar Phone "NULL allowed"
    }

    RoomTypes {
        int RoomTypeID PK "AUTO_INCREMENT"
        varchar TypeName UK "NOT NULL"
        varchar Description "NULL allowed"
        decimal PricePerNight "NOT NULL"
    }

    Rooms {
        int RoomID PK "AUTO_INCREMENT"
        varchar RoomNumber UK "NOT NULL"
        int RoomTypeID FK "NOT NULL"
        varchar RoomStatus "DEFAULT Available"
    }

    Reservations {
        int ReservationID PK "AUTO_INCREMENT"
        int GuestID FK "NOT NULL"
        int RoomID FK "NOT NULL"
        date CheckInDate "NOT NULL"
        date CheckOutDate "NOT NULL"
        varchar ReservationStatus "DEFAULT Pending"
    }

    Payments {
        int PaymentID PK "AUTO_INCREMENT"
        int ReservationID FK "NOT NULL"
        date PaymentDate "NOT NULL"
        decimal Amount "NOT NULL"
        varchar PaymentMethod "NOT NULL"
    }
```
