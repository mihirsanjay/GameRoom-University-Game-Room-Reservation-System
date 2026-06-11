# GameRoom — University Game Room Reservation System

## Overview

GameRoom is a reservation and inventory management platform for university game rooms. Students can browse available assets, book time slots, and check out equipment — all through their existing university login. Staff and admins get a clear view of inventory status, upcoming bookings, and room utilization.

---

## What the app does

### For students

- Log in with their university account
- Browse available consoles, table tennis tables, and equipment by date and time
- Reserve a time slot for a specific asset (e.g. PlayStation 5, Table Tennis Table 2)
- Optionally pick a game title when booking a console
- Join a waitlist when a slot is full and get notified if it opens up
- Cancel a reservation ahead of time
- View upcoming and past reservations

### For staff and admins

- Manage the asset catalog: consoles, tables, games, and equipment
- Mark items as available, in-use, or out of service
- View all reservations across the game room
- Cancel or modify bookings on behalf of students
- Monitor room utilization and identify peak hours

---

## Assets managed

| Category | Items |
|---|---|
| Gaming consoles | PlayStation 5 (×2), Xbox Series X (×2), Nintendo Switch (×2) |
| Console games | Multiple titles per console, multiple copies per title |
| Table tennis | Tables (×N), rackets, balls |

---

## Check-in

To confirm attendance, students must check in through the web app within a 15-minute window before their slot starts. Here's how it works:

1. A unique check-in code and a check-in link are emailed to the student immediately upon booking
2. The code is inactive until 15 minutes before the slot starts — it will not be accepted before that window opens
3. The student clicks the link and enters the code any time within that 15-minute window
4. If the code is not entered before the slot begins, the reservation is automatically cancelled
5. The freed slot is immediately offered to the next person on the waitlist, or made publicly available if no waitlist exists

This replaces any need for physical check-in hardware.

---

## Key rules

- Students can hold a maximum of 2 active reservations at a time
- Slots are booked in fixed windows (e.g. 1 or 2 hours)
- Cancellations must be made at least a set number of hours in advance
- Failing to check in on time counts as a no-show and automatically forfeits the slot
- Repeated no-shows may result in a temporary booking restriction
- Equipment like rackets and balls are checked out by quantity, not by individual slot

---

## Notifications

Students receive automated alerts for:
- Booking confirmation — includes check-in code and check-in link
- Waitlist promotion when a spot opens
- Cancellation confirmation — including auto-cancellation due to missed check-in

---
