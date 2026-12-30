---
name: get-started
description: Use when somebody connects udansa Hub for the first time, asks what the connection can do or how something works in the hub, or when a tool they expect is missing. Shows the linked dance business and useful first tasks.
---

# Get started with udansa Hub

udansa Hub is where dance schools, teachers and event organisers run their courses and events. This connection works on the one business the user approved when signing in.

Answer in the language of the user. Say "udansa" in lower case.

## First steps

1. Call `udansa_key_info`. It returns the type of the business and what the user allowed per area: `read`, `create`, `update`, `delete`.
2. Call `udansa_courses_list` and `udansa_events_list` with a small `limit` (for example 20) if these areas may be read.
3. Tell the user in a few lines what you see: how many courses and events, the next dates, and what the user allowed you to change. No table of permissions, no internal names.
4. Offer two or three tasks that fit what you saw, for example planning a course, adding an event with early-bird tickets, or checking the listings for gaps.

## How something works in the hub

Call `udansa_search_help` with the `question` in the user's words and its `language` (for example `en`). Leave out names and other personal data. Answer from the passages it returns and give the link of the page. If nothing fits, say so instead of guessing.

## What this connection cannot do

Say so plainly instead of trying something else:

- It hands out no bookings, customers, payments or invoices. These steps still reach booked places, so take each only after a clear yes: ending the places of a festival workshop, with the right to delete, and cancelling a class date, with the right to change. A cancelled date releases the places reserved for it and moves trial lessons to the next one.
- It does not refund tickets. Setting an event to `cancelled` answers `conflict` as soon as somebody holds a ticket for it, paid or free. The user cancels such an event in the hub, where they can also choose to refund the tickets and to tell the guests.
- It does not create or start livestreams.
- It cannot search courses of other schools.

## When something is missing

- A tool is not listed: the user did not allow that area, or their role does not include it. They change it in the hub under Settings, Integrations, API keys: disconnect the app there and connect it again.
- A call answers `forbidden` with the reason `module_locked`: the feature is not part of this business's plan. Say that once and go on with what works. Do not recommend a plan.
- A call answers `rate_limited`: wait the seconds given in `retry_after_seconds`.
- Something is broken: if `udansa_open_support_ticket` is listed, offer to write to udansa support. Show the full text and send it only after the user agrees.
