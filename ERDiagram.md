# Hotel Reservation Management System

## Entity-Relationship Diagram

```mermaid
erDiagram
    Guests ||--o{ Reservations : makes
    RoomTypes ||--o{ Rooms : categorizes
    Rooms ||--o{ Reservations : assigned_to
    Reservations ||--o{ Payments : receives

    Guests {
        int GuestID PK "AUTO_INCREMENT, NOT NULL"
        varchar FirstName "NOT NULL"
        varchar LastName "NOT NULL"
        varchar Email UK "NOT NULL"
        varchar Phone "NULL allowed"
    }

    RoomTypes {
        int RoomTypeID PK "AUTO_INCREMENT, NOT NULL"
        varchar TypeName UK "NOT NULL"
        varchar Description "NULL allowed"
        decimal PricePerNight "NOT NULL"
    }

    Rooms {
        int RoomID PK "AUTO_INCREMENT, NOT NULL"
        varchar RoomNumber UK "NOT NULL"
        int RoomTypeID FK "NOT NULL"
        varchar RoomStatus "NOT NULL, DEFAULT Available"
    }

    Reservations {
        int ReservationID PK "AUTO_INCREMENT, NOT NULL"
        int GuestID FK "NOT NULL"
        int RoomID FK "NOT NULL"
        date CheckInDate "NOT NULL"
        date CheckOutDate "NOT NULL"
        varchar ReservationStatus "NOT NULL, DEFAULT Pending"
    }

    Payments {
        int PaymentID PK "AUTO_INCREMENT, NOT NULL"
        int ReservationID FK "NOT NULL"
        date PaymentDate "NOT NULL"
        decimal Amount "NOT NULL"
        varchar PaymentMethod "NOT NULL"
    }
```
