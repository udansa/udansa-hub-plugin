---
name: manage-class-dates
description: Use when the user wants to cancel, move or add single dates of a course in udansa Hub, for example because a teacher is ill, a room is taken or a class falls on a holiday.
---

# Manage single class dates

A course has sessions: one record per date. Change the session, not the course, when only one date is concerned.

## Find the date

1. Find the course with `udansa_courses_list`.
2. Call `udansa_sessions_list` with its `course_id` and a time span in `from` and `to`.
3. Name the date with weekday, day and local time, using the `timezone` of the session. Ask when more than one date fits.
4. A session with `is_freeday` is a day off taken over from another system. It does not take place and keeps its time.

## Cancel a date

- Use `udansa_sessions_update` with `is_cancelled: true`. Do not delete the session: people who look for it should see that it is cancelled.
- `notify_participants` is required. Ask the user: `true` sends an e-mail to the booked participants, `false` tells nobody. Never decide this for them.
- `cancellation_reason` is optional and public: everybody sees it on udansa.com and in the app, and it stands in the e-mail. Say so before you save.
- Suggest a neutral sentence without personal details, such as "No class because of the public holiday" or "We have to cancel this class at short notice". Never write that somebody is ill, not even when the user gives that as the reason. Write it in the language of the course's texts, not of the chat.
- Trial lessons move to the next session, and these people always get an e-mail with the new date.
- A session with paid single bookings answers `conflict`: it is cancelled in the hub, because refunds start there.
- Several dates: show one list, get one yes, then send one call per date.

## Move a date

- Send the new `start_datetime` and `end_datetime` together, as ISO 8601 with the offset that applies on that day.
- Look at `udansa_sessions_list` for the same time span first and say so when the course already has a date then.
- Booked participants are not told about a new time. Say that before you save, and that the user informs them from the hub. Only customers whose trial lesson had no date left get one by e-mail.
- A cancelled session keeps its time. To move it, send `is_cancelled: false` together with the new `start_datetime` and `end_datetime` in one call. Participants who were told of the cancellation get an e-mail with the new time; in two calls they could get the old one.

## Add a date

Use `udansa_sessions_create` with `course_id`, `start_datetime` and `end_datetime`, and a new `idempotency_key`. `topic` fits a hint such as "Catch-up class". Customers whose trial lesson had no date left may get this one by e-mail; say so before you save.

## Afterwards

Report what `meta.warnings` says in plain words. It names what is still left to do, for example a trial lesson without a later date.
