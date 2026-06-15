# Football Ticket Booking System

## Overview

This project is a database design and SQL assignment for a **Football Ticket Booking System**. The system manages football fans, tournament matches, and ticket bookings. The database is designed using proper relational database concepts including primary keys, foreign keys, and table relationships.

---

## Database Schema

The database contains three main tables:

### Users

Stores information about registered users and ticket managers.

| Column       | Description                    |
| ------------ | ------------------------------ |
| user_id      | Primary Key                    |
| full_name    | User's full name               |
| email        | User email address             |
| role         | Football Fan or Ticket Manager |
| phone_number | Contact number                 |

### Matches

Stores football match information.

| Column              | Description               |
| ------------------- | ------------------------- |
| match_id            | Primary Key               |
| fixture             | Competing teams           |
| tournament_category | Tournament name           |
| base_ticket_price   | Ticket price              |
| match_status        | Match availability status |

### Bookings

Stores ticket booking records.

| Column         | Description                     |
| -------------- | ------------------------------- |
| booking_id     | Primary Key                     |
| user_id        | Foreign Key → Users(user_id)    |
| match_id       | Foreign Key → Matches(match_id) |
| seat_number    | Stadium seat number             |
| payment_status | Booking payment status          |
| total_cost     | Final booking cost              |

---

## Entity Relationship Diagram (ERD)

### Relationships

* One User → Many Bookings
* One Match → Many Bookings
* Each Booking belongs to exactly one User
* Each Booking belongs to exactly one Match

---

## SQL Concepts Used

* SELECT
* WHERE
* LIKE
* ILIKE
* COALESCE
* INNER JOIN
* LEFT JOIN
* Aggregate Functions
* Subqueries
* ORDER BY
* LIMIT
* OFFSET

---

## Implemented Queries

### Query 1

Retrieve all available Champions League matches.

### Query 2

Search users using LIKE and ILIKE operators.

### Query 3

Handle NULL payment statuses using COALESCE.

### Query 4

Retrieve booking details with user names and match fixtures using INNER JOIN.

### Query 5

Display all users and their booking records using LEFT JOIN.

### Query 6

Find bookings with costs higher than the average booking cost.

### Query 7

Retrieve the top expensive matches using ORDER BY, LIMIT, and OFFSET.

---

## Project Files

```text
football-tickets-system/

├── README.md
├── QUERY.sql
├── ERD.png
```

## How to Run

1. Create a PostgreSQL database.
2. Execute the schema.sql file.
3. Insert sample data into the tables.
4. Run the queries from query.sql.

---

## Author

**MD. Sumon Khan**

---

## Assignment Information

**Course:** PostgreSQL Database Design & SQL

**Project:** Football Ticket Booking System

**Year:** 2026
