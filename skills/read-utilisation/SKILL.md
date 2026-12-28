---
name: read-utilisation
description: Use when the user asks how full their courses and events are, which ones need more participants, where a waiting list or a second date makes sense, or what to do first in udansa Hub.
---

# Read the utilisation

Answer with numbers from the hub and one clear suggestion for each finding.

## Get the numbers

1. If `udansa_advisor_demand` is listed, call it. It gives `capacity`, `booked_places`, `occupancy_percent` and `waitlist_enabled` for running courses and upcoming events. `udansa_advisor_overview` adds the counts, `udansa_advisor_insights` the open hints.
2. If these tools are not listed, read all pages of `udansa_courses_list` and `udansa_events_list` and compare `current_participants` with `max_participants`. Go on without mentioning the missing tools.
3. When `courses_truncated` or `upcoming_events_truncated` is true, say that the list is not complete.

## Read them right

- Without a capacity there is no percentage. Say how many places are booked and suggest to enter the number of places.
- An offer with the status `full` takes no more bookings, whatever the numbers say.
- The numbers are of this moment. They say nothing about earlier months, revenue or single people.
- Do not name a reason you cannot see. "Half empty, and the listing has no picture" is a finding. "Too expensive" is a guess.

## Suggest

- Full or nearly full: a second course at another time, or a waiting list if `waitlist_enabled` is false. For an event it can be switched on here, for a course in the hub.
- Few bookings and a start date soon: check the listing for gaps, then suggest a better text or a promo code with an end date.
- Start with at most three offers, the most urgent first. Give the `link` of each, if there is one.
- Change nothing on your own. Show what you would save and wait for a yes.
