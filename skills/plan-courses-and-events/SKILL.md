---
name: plan-courses-and-events
description: Use when the user wants to create, copy, change or reschedule dance courses, workshops, socials, parties or festivals in udansa Hub, including rooms, teachers, prices and ticket phases.
---

# Plan courses and events

What you save here can be visible on udansa.com at once and people can book it. So collect, show, then save.

## Before you save

1. Look up what exists instead of asking for ids: `udansa_locations_list`, `udansa_rooms_list`, `udansa_staff_list`. If a location or teacher is missing, offer to create it first.
2. Ask only for what is missing and matters: name, place, dates and times, price, number of places.
3. Show the plan in plain words with weekday, date, local time and price. Save after the user agrees. Several records: one list, one confirmation.
4. Send an `idempotency_key` with every create call, a new UUID per record. After a timeout, list first and see whether the record is there, then repeat with the same key.

## Dates and times

- Times are ISO 8601 with an offset. The user means the local time of the location: 19:30 in Berlin is `+01:00` in winter and `+02:00` in summer.
- An event that ends after midnight ends on the next day.

## Courses

- Required: `name`, `location_id`, `start_datetime`, `end_datetime`.
- `start_datetime` is the first lesson with its start time. `end_datetime` is the last lesson with its end time. `rhythm` says how often it repeats (`daily`, `weekly`, `biweekly`, `monthly`).
- Creating a course also creates its sessions. Report the number from `meta.sessions_generated` and any `meta.warnings`.
- `price` covers the whole course. Only a course without an end (`is_endless_course`) can cost a monthly price (`price_per_month`).
- `notes` of a course are internal. `description` is public.
- `instructor_ids` lists all teachers of a course; when it is empty, `instructor_id` is the teacher. Writing `instructor_id` replaces that whole list with one person. If a course has several teachers, say who would be dropped before you save, and send the user to the hub to swap only one of them.
- `booking_mode`: `paid_online` (paid on udansa), `free` or `at_door` (paid on site).

## Events

- Required: `name`, `start_datetime`, `end_datetime`, `category`.
- Tickets with several prices go into `price_categories`; each category has `phases` with `name`, `price`, `sales_start` and an optional `sales_end`. Early bird is a phase, not a category.
- `notes` of an event are public ("Good to know"). Never put internal remarks there.
- A series of events, hidden ticket categories and access codes are set up in the hub, not here.
- Tickets cannot be paid in instalments. If an older event still has them switched on, the user switches them off in the event form in the hub.

## Changing and deleting

- Read the record first, then send only the fields that change.
- Before you change a date, a place or a price, remind the user that people may have booked already. This connection does not see bookings and informs nobody.
- An event somebody holds a ticket for, paid or free, is cancelled in the hub, because only there the user can choose to refund the tickets and to tell the guests. Setting `status` to `cancelled` answers `conflict` with the number of tickets. Pass that on and leave the event as it is.
- Delete only what the user named, after a clear yes. A course or event with bookings answers `conflict`: explain it and leave it. So does a teacher with past lessons or corrected hours: offer to switch them off with `udansa_staff_update` and `is_active: false` instead.
