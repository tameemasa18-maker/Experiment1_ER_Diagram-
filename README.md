# ER Diagram Workshop – Completed Submission

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structures, including entities, relationships, attributes, and constraints.

---

# Scenario A: City Fitness Club Management

**Business Context:**

FlexiFit Gym wants a database to manage its members, trainers, and fitness programs.

## Requirements
- Members register with name, membership type, and start date.
- Each member can join multiple programs (Yoga, Zumba, Weight Training).
- Trainers are assigned to programs; a program may have multiple trainers.
- Members may book personal training sessions with trainers.
- Attendance is recorded for each session.
- Payments are tracked for memberships and sessions.

## ER Diagram

```mermaid
erDiagram
    MEMBER ||--o{ MEMBER_PROGRAM : joins
    PROGRAM ||--o{ MEMBER_PROGRAM : includes
    PROGRAM ||--o{ PROGRAM_TRAINER : assigned
    TRAINER ||--o{ PROGRAM_TRAINER : teaches
    MEMBER ||--o{ PT_SESSION : books
    TRAINER ||--o{ PT_SESSION : conducts
    PT_SESSION ||--o| ATTENDANCE : records
    MEMBER ||--o{ PAYMENT : makes

    MEMBER {
        int member_id PK
        string name
        string membership_type
        date start_date
    }
    PROGRAM {
        int program_id PK
        string program_name
        string description
    }
    TRAINER {
        int trainer_id PK
        string trainer_name
        string phone
        string specialty
    }
    MEMBER_PROGRAM {
        int member_id PK, FK
        int program_id PK, FK
        date join_date
    }
    PROGRAM_TRAINER {
        int program_id PK, FK
        int trainer_id PK, FK
    }
    PT_SESSION {
        int session_id PK
        int member_id FK
        int trainer_id FK
        datetime session_date
    }
    ATTENDANCE {
        int attendance_id PK
        int session_id FK
        string status
        time check_in
    }
    PAYMENT {
        int payment_id PK
        int member_id FK
        int session_id FK
        decimal amount
        date payment_date
        string method
        string purpose
    }
```

## Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|---|---|---|
| MEMBER | member_id (PK), name, membership_type, start_date | Stores member details |
| PROGRAM | program_id (PK), program_name, description | Stores fitness programs |
| TRAINER | trainer_id (PK), trainer_name, phone, specialty | Stores trainer details |
| MEMBER_PROGRAM | member_id (PK, FK), program_id (PK, FK), join_date | Resolves member-program M:N relationship |
| PROGRAM_TRAINER | program_id (PK, FK), trainer_id (PK, FK) | Resolves program-trainer M:N relationship |
| PT_SESSION | session_id (PK), member_id (FK), trainer_id (FK), session_date | Stores personal training sessions |
| ATTENDANCE | attendance_id (PK), session_id (FK), status, check_in | Records session attendance |
| PAYMENT | payment_id (PK), member_id (FK), session_id (FK), amount, payment_date, method, purpose | Tracks membership and session payments |

## Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|---|---|---|---|
| MEMBER – MEMBER_PROGRAM | 1:M | Member optional; enrolment mandatory | A member can join multiple programs |
| PROGRAM – MEMBER_PROGRAM | 1:M | Program optional; enrolment mandatory | A program can have many members |
| PROGRAM – TRAINER | M:N | Both optional | A program can have multiple trainers |
| MEMBER – PT_SESSION | 1:M | Member optional; session mandatory | A member can book multiple sessions |
| TRAINER – PT_SESSION | 1:M | Trainer optional; session mandatory | A trainer can conduct multiple sessions |
| PT_SESSION – ATTENDANCE | 1:0..1 | Session optional; attendance mandatory when recorded | Attendance is recorded for each session |
| MEMBER – PAYMENT | 1:M | Member optional; payment mandatory | A member can make multiple payments |

## Assumptions
1. Each member has a unique member ID.
2. A member can enroll in multiple fitness programs.
3. Each personal training session is assigned to one member and one trainer.
4. Membership payments and session payments are distinguished using the payment purpose attribute.
5. The session_id in PAYMENT is optional for membership payments.

---

# Scenario B: City Library Event & Book Lending System

**Business Context:**

The Central Library wants to manage book lending and cultural events.

## Requirements
- Members borrow books, with loan and return dates tracked.
- Each book has title, author, and category.
- Library organizes events; members can register.
- Each event has one or more speakers/authors.
- Rooms are booked for events and study.
- Overdue fines apply for late returns.

## ER Diagram

```mermaid
erDiagram
    LIBRARY_MEMBER ||--o{ LOAN : borrows
    BOOK ||--o{ LOAN : borrowed_in
    LOAN ||--o| FINE : incurs
    LIBRARY_MEMBER ||--o{ EVENT_REGISTRATION : registers
    EVENT ||--o{ EVENT_REGISTRATION : receives
    EVENT ||--|{ EVENT_SPEAKER : features
    SPEAKER ||--o{ EVENT_SPEAKER : participates
    ROOM ||--o{ ROOM_BOOKING : has
    EVENT o|--o{ ROOM_BOOKING : uses

    LIBRARY_MEMBER {
        int member_id PK
        string name
        string email
        string phone
        date join_date
    }
    BOOK {
        int book_id PK
        string title
        string author
        string category
    }
    LOAN {
        int loan_id PK
        int member_id FK
        int book_id FK
        date loan_date
        date due_date
        date return_date
    }
    FINE {
        int fine_id PK
        int loan_id FK
        decimal amount
        date assessed_date
        string paid_status
    }
    EVENT {
        int event_id PK
        string title
        date event_date
        string event_type
    }
    SPEAKER {
        int speaker_id PK
        string speaker_name
        string affiliation
    }
    EVENT_SPEAKER {
        int event_id PK, FK
        int speaker_id PK, FK
    }
    EVENT_REGISTRATION {
        int registration_id PK
        int member_id FK
        int event_id FK
    }
    ROOM {
        int room_id PK
        string room_name
        int capacity
    }
    ROOM_BOOKING {
        int booking_id PK
        int room_id FK
        int event_id FK
        date booking_date
        time start_time
        time end_time
        string purpose
    }
```

## Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|---|---|---|
| LIBRARY_MEMBER | member_id (PK), name, email, phone, join_date | Stores library member details |
| BOOK | book_id (PK), title, author, category | Stores book information |
| LOAN | loan_id (PK), member_id (FK), book_id (FK), loan_date, due_date, return_date | Records book borrowing |
| FINE | fine_id (PK), loan_id (FK), amount, assessed_date, paid_status | Stores overdue fines |
| EVENT | event_id (PK), title, event_date, event_type | Stores library events |
| SPEAKER | speaker_id (PK), speaker_name, affiliation | Stores speaker details |
| EVENT_SPEAKER | event_id (PK, FK), speaker_id (PK, FK) | Resolves event-speaker M:N relationship |
| EVENT_REGISTRATION | registration_id (PK), member_id (FK), event_id (FK) | Stores event registrations |
| ROOM | room_id (PK), room_name, capacity | Stores room details |
| ROOM_BOOKING | booking_id (PK), room_id (FK), event_id (FK), booking_date, start_time, end_time, purpose | Stores room booking information |

## Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|---|---|---|---|
| LIBRARY_MEMBER – LOAN | 1:M | Member optional; loan mandatory | A member can borrow many books |
| BOOK – LOAN | 1:M | Book optional; loan mandatory | A book can appear in many loan records |
| LOAN – FINE | 1:0..1 | Loan optional; fine mandatory | A loan may incur one overdue fine |
| LIBRARY_MEMBER – EVENT – EVENT_REGISTRATION | M:N | Registration mandatory | Members can register for multiple events |
| EVENT – SPEAKER | M:N | Each event must have at least one speaker | Events can have multiple speakers |
| ROOM – ROOM_BOOKING | 1:M | Room optional; booking mandatory | A room can have multiple bookings |
| EVENT – ROOM_BOOKING | 1:0..M | Event optional; booking optional | Rooms can be booked for events or study |

## Assumptions
1. Each library member has a unique member ID.
2. Each loan record contains one book and one member.
3. A fine is generated only when a book is returned after its due date.
4. Each event must have at least one speaker.
5. A room can be booked for events or individual study purposes.
6. Overlapping room bookings are not allowed.
7. BOOK represents a catalogue title. Physical copies can be tracked separately if required.

---

# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**

A popular restaurant wants to manage reservations, orders, and billing.

## Requirements
- Customers can reserve tables or walk in.
- Each reservation includes date, time, and number of guests.
- Customers place food orders linked to reservations.
- Each order contains multiple dishes; dishes belong to categories (starter, main, dessert).
- Bills are generated per reservation, including food and service charges.
- Waiters are assigned to serve reservations.

## ER Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ RESERVATION : makes
    DINING_TABLE ||--o{ RESERVATION : assigned
    WAITER ||--o{ RESERVATION : serves
    RESERVATION ||--o{ FOOD_ORDER : contains
    CATEGORY ||--o{ DISH : classifies
    FOOD_ORDER ||--|{ ORDER_ITEM : includes
    DISH ||--o{ ORDER_ITEM : appears_in
    RESERVATION ||--o| BILL : generates

    CUSTOMER {
        int customer_id PK
        string customer_name
        string phone
    }
    DINING_TABLE {
        int table_id PK
        int table_number
        int capacity
    }
    WAITER {
        int waiter_id PK
        string waiter_name
        string phone
    }
    RESERVATION {
        int reservation_id PK
        int customer_id FK
        int table_id FK
        int waiter_id FK
        date reservation_date
        time reservation_time
        int number_of_guests
        string reservation_type
    }
    FOOD_ORDER {
        int order_id PK
        int reservation_id FK
        datetime order_time
        string status
    }
    CATEGORY {
        int category_id PK
        string category_name
    }
    DISH {
        int dish_id PK
        int category_id FK
        string dish_name
        decimal price
    }
    ORDER_ITEM {
        int order_id PK, FK
        int dish_id PK, FK
        int quantity
        decimal unit_price
    }
    BILL {
        int bill_id PK
        int reservation_id FK
        decimal food_total
        decimal service_charge
        decimal total_amount
        string payment_status
    }
```

## Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|---|---|---|
| CUSTOMER | customer_id (PK), customer_name, phone | Stores customer details |
| DINING_TABLE | table_id (PK), table_number, capacity | Stores restaurant table information |
| WAITER | waiter_id (PK), waiter_name, phone | Stores waiter details |
| RESERVATION | reservation_id (PK), customer_id (FK), table_id (FK), waiter_id (FK), reservation_date, reservation_time, number_of_guests, reservation_type | Stores table reservations and walk-ins |
| FOOD_ORDER | order_id (PK), reservation_id (FK), order_time, status | Stores customer orders |
| CATEGORY | category_id (PK), category_name | Stores dish categories |
| DISH | dish_id (PK), category_id (FK), dish_name, price | Stores menu items |
| ORDER_ITEM | order_id (PK, FK), dish_id (PK, FK), quantity, unit_price | Resolves order-dish M:N relationship |
| BILL | bill_id (PK), reservation_id (FK), food_total, service_charge, total_amount, payment_status | Stores billing details |

## Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|---|---|---|---|
| CUSTOMER – RESERVATION | 1:M | Customer optional; reservation mandatory | A customer can make multiple reservations |
| DINING_TABLE – RESERVATION | 1:M over time | Table optional; reservation mandatory for table bookings | A table can have multiple reservations at different times |
| WAITER – RESERVATION | 1:M | Waiter optional; reservation mandatory | A waiter can serve multiple reservations |
| RESERVATION – FOOD_ORDER | 1:M | Reservation optional; order mandatory | A reservation can have multiple food orders |
| CATEGORY – DISH | 1:M | Category optional; dish mandatory | A category contains multiple dishes |
| FOOD_ORDER – DISH | M:N | Order item mandatory | An order contains multiple dishes |
| RESERVATION – BILL | 1:0..1 | Reservation optional; bill mandatory | Each reservation generates one bill at checkout |

## Assumptions
1. Each customer has a unique customer ID.
2. Walk-in customers are represented using a reservation with reservation_type = 'Walk-in'.
3. Each reservation is assigned one dining table and one waiter.
4. A reservation can have multiple food orders.
5. Each dish belongs to one category.
6. ORDER_ITEM stores quantity and unit_price at the time of ordering.
7. A bill is generated for each reservation during checkout.
8. The bill includes food total and service charges.
9. Two active reservations cannot occupy the same table at overlapping times.

---

# General Design Notes

1. **Primary Key (PK):** Uniquely identifies each record in a table.
2. **Foreign Key (FK):** Establishes relationships between tables.
3. **One-to-One (1:1):** One entity is associated with one entity.
4. **One-to-Many (1:M):** One entity is associated with multiple entities.
5. **Many-to-Many (M:N):** Multiple entities are associated with multiple entities.
6. **Associative Entity:** Resolves many-to-many relationships into separate entities.
7. **Participation Constraint:** Defines whether participation in a relationship is mandatory or optional.

## Conclusion

Through these three scenarios, ER modeling concepts such as entities, attributes, primary keys, foreign keys, relationships, cardinality, and participation constraints are applied to real-world database applications. These ER diagrams provide a foundation for designing structured and efficient relational databases.
