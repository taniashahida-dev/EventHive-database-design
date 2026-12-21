# EventHive Event Management & Ticket Booking System

## Project Overview

EventHive is a PostgreSQL database project for an event management and ticket booking platform. It stores users (organizers and attendees), events, and ticket bookings, and answers practical questions such as full booking history, which events have never been booked, which upcoming tech events still have available seats, and how much revenue confirmed bookings have generated.

The project demonstrates relational database design (primary keys, foreign keys, and constraints) together with the four core SQL query types: joins, existence checks, filtering, and grouping.

## Design Considerations

- The database has three tables: `users`, `events`, and `bookings`.
- Both attendees and organizers can book tickets, though an organizer cannot book tickets for their own event.
- One user can make multiple bookings (including booking the same event more than once), and one event can be booked by many users.
- User roles and booking statuses use `CHECK` constraints instead of `ENUM` types, making allowed values easy to update later.
- Each booking saves `total_price` as a snapshot at the time of booking (`tickets_booked * price`), so later changes to an event's ticket price do not alter historical booking records.
- The number of `available_seats` for an event always stays between `0` and `total_seats`. Confirmed bookings deduct seats, while cancelled bookings restore them and remain stored in history without counting toward sales or revenue.
- Event titles are not unique, allowing multiple events to share the same title.
- Passwords are stored as hashes, never as plain text.
- Every table includes `created_at` and `updated_at` timestamps (`timestamptz`) that are maintained automatically.
- SQL keywords are written in `UPPERCASE` and full table names are used as qualifiers to keep every query clear and unambiguous.

## Database Tables

### Users Table
Stores the registered people who use the platform as attendees or organizers.

Attributes:
- `id` (`serial`, Primary Key, auto-generated)
- `name` (`varchar(100)`, required)
- `email` (`varchar(150)`, Unique, required)
- `password` (`text`, required, hashed)
- `role` (`varchar(20)`, `attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at` (`timestamptz`)

### Events Table
Stores the events created by organizers along with schedule, seat capacity, and ticket pricing.

Attributes:
- `id` (`serial`, Primary Key, auto-generated)
- `title` (`varchar(200)`, required, not unique because multiple events can share a title)
- `description` (`text`, required)
- `category` (`varchar(50)`, required, e.g., `tech`, `music`, `workshop`)
- `date` (`timestamptz`, required, timezone-aware event start date and time)
- `location` (`varchar(200)`, required, venue or `Online`)
- `total_seats` (`int`, greater than `0`)
- `available_seats` (`int`, between `0` and `total_seats`)
- `price` (`decimal(10,2)`, `0.00` or more, two decimal places)
- `organizer_id` (`int`, Foreign Key referencing `users.id`)
- `created_at`, `updated_at` (`timestamptz`)

### Bookings Table
Stores every ticket reservation made by a user for an event. It links `users` and `events` and preserves booking history.

Attributes:
- `id` (`serial`, Primary Key, auto-generated)
- `event_id` (`int`, Foreign Key referencing `events.id`)
- `attendee_id` (`int`, Foreign Key referencing `users.id`)
- `tickets_booked` (`int`, `1` or more)
- `total_price` (`decimal(10,2)`, `0.00` or more, fixed at booking time)
- `status` (`varchar(20)`, `confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at` (`timestamptz`)

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
| :--- | :---: | :---: | :--- |
| User (Organizer) → Events | 1:N | N:1 | An organizer can create zero or more events. Each event belongs to one organizer. |
| User (Attendee) → Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | An event can receive zero or more bookings. Each booking is for one event. |
| Users ↔ Events | M:N | M:N | A user can attend many events and an event can have many attendees. The `bookings` table sits in the middle and holds extra details such as ticket count, total price, and status. |

## ERD

[EventHive Database ERD](https://drawsql.app/teams/tania-shahida/diagrams/eventhive)

## `queries.sql` Explanation

All four queries are written in the `queries.sql` file, in order, and each one is labelled with a comment (`-- Query 1` to `-- Query 4`).

### Query 1: INNER JOIN
**Requirement:**
Show every booking with the attendee's name, event title, tickets booked, total price, and status, oldest booking first.

**Explanation:**
The `bookings` table is joined to `users` through `attendee_id` and to `events` through `event_id`, both using `INNER JOIN`.
Because of the foreign keys, every booking references a valid user and a valid event, so no booking row is dropped.
Both `confirmed` and `cancelled` bookings are included, and `ORDER BY bookings.id ASC` returns the results in the required order.

### Query 2: NOT EXISTS
**Requirement:**
Find events that have never received any booking.

**Explanation:**
For each event, the inner `SELECT` checks whether any row in `bookings` references that event's ID (`bookings.event_id = events.id`).
`NOT EXISTS` keeps the event only when no matching booking row is found.
An event whose only booking was later cancelled still has booking history, so it is excluded from the result. The output is ordered by `id ASC`.

### Query 3: WHERE
**Requirement:**
List `tech` events starting on or after `2027-02-01 09:00:00+06` that still have at least one available seat.

**Explanation:**
Three conditions are combined with `AND`: `category` equals `'tech'`, `available_seats` is greater than `0`, and `date` is on or after `'2027-02-01 09:00:00+06'` (inclusive).
Sold-out tech events or events scheduled earlier are filtered out.
The result is sorted by `date ASC`, then by `id ASC`.

### Query 4: GROUP BY and HAVING
**Requirement:**
Find events with more than two `confirmed` bookings and show the number of confirmed bookings, total tickets sold, and total revenue earned for each.

**Explanation:**
`events` and `bookings` are joined using `INNER JOIN` on `event_id`, and `WHERE bookings.status = 'confirmed'` filters out `cancelled` bookings before grouping so cancelled tickets never count toward sales or revenue.
`GROUP BY events.id, events.title` creates one group per event, keeping separate events that share the same title from merging together.
`HAVING COUNT(bookings.id) > 2` then keeps only events with more than two confirmed bookings after `COUNT` and `SUM` are calculated.
The result is sorted by `revenue DESC` (highest first), then by `events.id ASC`.

## Key Features

- Clean three-table relational design with primary keys, foreign keys, and `CHECK` constraints
- Price snapshot stored at booking time (`total_price`) to protect historical revenue data
- Use of `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`
- Queries tested in PostgreSQL against a sample dataset

## Viva Video

[EventHive Viva Video](https://drive.google.com/drive/folders/1CY66_6x55HXMQM4k4hgAvN7_EiLoOZCK?usp=sharing)

## Conclusion

EventHive shows how an event management and ticket booking platform can be modelled with three related PostgreSQL tables and queried using joins, existence checks, filters, and grouped revenue reports.
