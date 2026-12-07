---
name: m-events-organizer
description: Use when the user wants to create, publish, change, cancel or promote events in M or M Perfect Strangers, post an update to people going, manage co-hosts, tickets, check-in, ratings, team or organizer profile, or read event numbers. Uses the m-for-business MCP server.
---

# Running events in M with the m-for-business tools

1. Start with `whoami` (or `organizer_get`) to see which organizer the connection belongs to and what it may do.
2. Creating an event: `create_event` needs `title`, `startsAt` (ISO 8601 with offset), and `place` (`uniqueId` from
   `places_search`, or `name`, `address`, `city`, `latitude`, `longitude`). Send an `externalId` so sending the same
   event again updates it instead of making a copy. It is published at once unless `publish: false`.
3. Changing: `update_event` changes only the fields you send. `cancel_event` tells everyone going; confirm with the
   user first. Unpublishing or deleting also needs a clear yes.
4. Telling people: `post_update` sends the text (and an image) to everyone going. Keep it short; it becomes a push.
5. Tickets: `tickets_types` / `tickets_type_save` for ticket types, `tickets_sales` and `tickets_orders` for sales,
   `tickets_checkin` at the door, `tickets_refund` only after the user confirms the order and amount.
6. Numbers: `get_stats` for one event, `organizer_overview` for the dashboard view.
7. Never ask for payment details. Plans and promotions are bought on socialevents.cz/business; `ads_create_draft`
   only makes a draft the user pays for there.
8. People who go to events stay private: you only get counts and opted-in first names. Do not try to get more.
