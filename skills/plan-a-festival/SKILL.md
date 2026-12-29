---
name: plan-a-festival
description: Use when the user wants to build or change the programme of a festival or congress in udansa Hub, with many workshops, shows and parties in several rooms, bookable places, or wants to know what is on the site plan of a location.
---

# Plan a festival

A festival is one event with a programme: a list of items, each with a day, a time and a room. What you save is visible on udansa.com and in the app as soon as the event is public.

## Before you write

1. Find the event with `udansa_events_list`. If it does not exist yet, create it first with `udansa_events_create`.
2. Read what is there with `udansa_events_programme_get`, page by page until the answer says there is no more. For a large programme ask only for the fields you need, or for one `day`.
3. Look up rooms with `udansa_rooms_list` and teachers with `udansa_staff_list`. Match names from the user's list to them and show every name that did not match. Create missing rooms and teachers only after a yes.
4. Check the list for two items in one room at the same time and for a teacher in two rooms at once. The hub shows such overlaps, a call does not refuse them.
5. Show the plan by day and room, with the number of items. One yes is enough for the whole list.

## Write the programme

- Use `udansa_events_programme_update` with many changes in one call, 100 to 200 at a time, for example one festival day per call. Never send one call per item.
- Every item has an `id` that you choose when you create it. Pick short, stable ones such as "fri-salsa-1", and never use one that the programme already has for something else: that would change the old item.
- A new item needs `title`, `date`, `time_start` and `time_end`. For a change send the `id` and only what changes. Items you do not name stay as they are.
- Use `room_id` for a room of the location. `room` is free text for a place that is not in the list of rooms.
- One wrong entry refuses the whole call, and nothing of it is saved. The answer names the position, counted from 0. Correct it and send the same call again; that is safe, also after a timeout.

## Times after midnight

- Times are local times of the event, without an offset.
- An item that ends after midnight keeps its start day: 23:00 to 03:00 is one item with one `date`.
- An item that starts after midnight has the next calendar day as `date`. A party at 01:00 in the night from Friday to Saturday has the date of Saturday, and still belongs to Friday evening: `day` in the answer says so. Everything that starts before 05:00 counts to the evening before.
- When the user says "Friday, 1 am", ask or say which night you mean.

## Bookable workshops

- `bookable: true` lets guests with a ticket book a place: on udansa.com with the link in their ticket mail, or in the udansa app. The app needs a version that shows the workshop programme, so for guests name the link in the mail first. `capacity` limits all places, `capacity_leader` and `capacity_follower` limit one role. Without a limit everybody gets a place.
- This needs a plan with workshops. The answer `module_locked` means that the plan of the school does not include it: say so and save the items without `bookable`.
- `waitlist` is on for a new bookable item. When a place becomes free, the next person moves up or is offered it by itself.
- How many workshops a guest may book, and from when, is set in the hub under "Booking rules", not here.

## When something is held back

- An item with booked places or people waiting is not deleted and not made not bookable. It stays as it is and is listed under "blocked" with its numbers; the other changes of the call are saved. If nothing else was left to do, the answer is `conflict`.
- That is no error to work around. Tell the user which items are concerned and how many guests, and ask what they want.
- Only after a clear yes for these items send the change again with `end_bookings: true`. The guests lose their place and get a message. This cannot be taken back.
- Deleting an item and `end_bookings` need the right to delete events. If the answer says that `events:delete` is missing, tell the user: the item can be deleted in the hub. For the assistant to do it, the app has to be connected again with deleting allowed on the sign-in page; an API key needs a new key with that right.
- Moving a booked workshop to another time or room is saved at once, and its guests are told. Say so before you save. Fewer places than are taken cost nobody their place.
- Names of guests are never part of an answer. For a list of names send the user to the hub.

## The site plan

`udansa_locations_site_plan_get` says whether a location has a site plan, whether guests see it (`status` is none, draft or published), and which floors, rooms, points and signs are on it. A room on the plan without `room_id` is not linked to a room of the location; suggest linking it in the hub, so that the programme leads guests to the right place. Drawing, publishing and printing signs happen in the hub. udansa does not know where a person is inside a building; the plan shows the way from a sign or a chosen place.

## Afterwards

Report how many items were saved and deleted, what was held back, and what `meta.warnings` says, in plain words.
