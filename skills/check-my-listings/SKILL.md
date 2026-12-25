---
name: check-my-listings
description: Use when the user wants to review their udansa Hub courses and events, find missing descriptions, prices, images, teachers or outdated entries, improve texts, or see which courses are nearly full.
---

# Check my listings

Find what keeps dancers from booking, and fix it with the user.

## Collect

1. Read all pages of `udansa_courses_list` and `udansa_events_list` with `limit` and `offset`. `filter` and `sort` only work on the page that was fetched, so never conclude "none" from one page.
2. If `udansa_advisor_insights` is listed, read it too: it holds the open hints of the hub. If it is not listed, go on without it and do not mention it.

## Look for

- Offers that are over or far in the past but still open for registration.
- Missing `description`, `image_url`, `price`, `styles`, `level` or teacher. A course has no teacher only when `instructor_ids` and `instructor_id` are both empty: imported courses fill `instructor_id` alone. Events have `instructor_ids` only.
- Descriptions that do not say who the course is for, what people learn and what to bring.
- Two offers in the same room at the same time.
- Free places: compare `current_participants` with `max_participants`. A course whose `status` is `full` has none, whatever the numbers say.

## Report

- Start with the three things that matter most, each with the name of the offer. Then the rest, grouped.
- Say what you checked, for example "14 courses and 6 events". Name only gaps you saw in the data.
- Numbers of participants are what the hub stores, not a forecast.

## Fix

- Write new texts in the language of the existing ones. Use only facts from the record or from the user: no invented prices, awards, reviews or promises.
- Show old and new side by side and save with `udansa_courses_update` or `udansa_events_update` after the user agrees.
