# M for Business MCP server

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-tech.brouky%2Fm--for--business-134A31)](https://registry.modelcontextprotocol.io/v0/servers?search=tech.brouky/m-for-business)
[![M for Business MCP connector](https://glama.ai/mcp/connectors/tech.brouky/m-for-business/badges/score.svg)](https://glama.ai/mcp/connectors/tech.brouky/m-for-business)
[![mcptry](https://mcptry.com/badge/tech.brouky/m-for-business)](https://mcptry.com/servers/tech.brouky/m-for-business)

Run your events in **M** ([M: Dates & Friends IRL](https://www.mtheapp.com)) and **M Perfect Strangers**
([perfectstrangers.app](https://perfectstrangers.app)) from Claude, ChatGPT, Cursor or any MCP client.
Create and publish events, post updates to everyone going, invite co-hosts, sell tickets and check guests in,
answer ratings, manage your team and organizer profile, and read your numbers. Events show up in both apps and on
[socialevents.cz](https://socialevents.cz), labelled with your organizer name.

Published by [Brouky](https://brouky.tech) (Harambe Czech s.r.o., Prague).

## Find events: no sign-in

A second endpoint searches the events listed on [socialevents.cz](https://socialevents.cz) (Prague, other Czech cities and
other countries) with no sign-in and no key:

```
https://socialevents.cz/api/mcp/events
```

It has three read-only tools: `search_events`, `get_event` and `list_cities`. Add it as a custom connector in Claude or
ChatGPT, or:

```json
{
  "mcpServers": {
    "socialevents": { "type": "http", "url": "https://socialevents.cz/api/mcp/events" }
  }
}
```

The same data as JSON: `GET https://socialevents.cz/api/v1/events?city=prague&when=weekend` (no key; see
[socialevents.cz/developers](https://socialevents.cz/developers)). The organizer endpoint below has these three tools too.

## Connect

Remote MCP server, streamable HTTP:

```
https://socialevents.cz/api/mcp
```

Sign-in is OAuth 2.1 with dynamic client registration ("Sign in with M"): no API key needed. You sign in with
your M account, pick the organizer and press Allow. Only an organizer's owner or admin can connect.
An organizer API key (`mev_…`, Dashboard → API keys) also works as `Authorization: Bearer <key>`.

- **Claude** (claude.ai, desktop, mobile): Settings → Connectors → Add custom connector, URL `https://socialevents.cz/api/mcp`.
- **Claude Code**: `claude mcp add --transport http m-business https://socialevents.cz/api/mcp`, then `/mcp` → Authenticate.
  Or install this repo as a plugin:
  ```
  /plugin marketplace add matyasbroukal/m-for-business-mcp
  /plugin install m-for-business@m-for-business
  ```
- **ChatGPT**: Settings → Apps & Connectors → Advanced → Developer mode → Create, URL above, authentication OAuth.
- **Cline**: MCP Servers → Remote Servers → name `m-for-business`, URL above, then sign in when Cline opens the browser. Agents can follow [`llms-install.md`](llms-install.md).
- **Cursor / VS Code / others**: add a remote (HTTP) server with the URL above.

```json
{
  "mcpServers": {
    "m-for-business": { "type": "http", "url": "https://socialevents.cz/api/mcp" }
  }
}
```

## Try it on Glama

The server is listed as a [Glama connector](https://glama.ai/mcp/connectors/tech.brouky/m-for-business). There you can
browse its tools and their quality score, and test it online in the [MCP Inspector](https://glama.ai/mcp/inspector)
before you add it to your own client.

## What it will not do

- **No buying.** Plans and promotions are paid on [socialevents.cz/business](https://socialevents.cz/business), never through MCP.
- **No attendee identities.** Tools return counts, and first names only of people who chose to share them.
- Each connection is a key named "<app> (connector)" in Dashboard → API. Revoke it there to disconnect.

## Tools (event search, no sign-in)

| Tool | What it does |
| --- | --- |
| `search_events` | Find upcoming events by city, country, dates (`when` or `from`/`to`), topic, free or paid, format and words. *(read-only)* |
| `get_event` | One event by id, with its description, venue, organizer and links. *(read-only)* |
| `list_cities` | Cities with upcoming events, with counts and this weekend's count. *(read-only)* |

## Tools (organizer)

76 tools. Every tool carries MCP annotations (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`,
`openWorldHint`). Tools that cancel, delete, hide or refund are marked destructive so your client asks before running them.

The tool list is public: `tools/list` (and `ping`) answer without signing in, so you can see every tool before you
connect. Running a tool (`tools/call`) needs "Sign in with M" or an organizer key.

| Tool | What it does |
|---|---|
| `create_event` | Create an event in M and M Perfect Strangers. Published immediately unless publish is false. Same externalId + source updates the existing event. |
| `update_event` | Change an event. Only the fields you send change. publish true/false publishes or unpublishes it. |
| `cancel_event` | Cancel an event. Final: people going are told. Optional reason. *(destructive)* |
| `list_events` | List your events, newest start first. *(read-only)* |
| `get_event` | One event with its link and counts. *(read-only)* |
| `post_update` | Post an update on the event page; everyone going gets it by push and email. |
| `get_stats` | Views, interested, going and checked-in counts for an event (never who). *(read-only)* |
| `organizer_get` | Your organizer: name, type, city, slug, plan and limits, team, places. *(read-only)* |
| `organizer_update` | Edit your organizer profile: name, city, country, bio (about), photo/logo (logoUrl), cover, website, contactEmail (where M for Business emails go). |
| `organizer_profile` | Your public profile as people see it (socialevents.cz/o/<slug>): rating, upcoming and past events. *(read-only)* |
| `organizer_overview` | Dashboard numbers: events by state, last 30 days views/going, upcoming events, promotions. *(read-only)* |
| `media_upload` | Upload an image (base64, max 3 MB) and get an https URL for logos, covers, event images or posts. |
| `places_search` | Find M map places (venues) by name to use as an event place (uniqueId). *(read-only)* |
| `places_link` | Claim a map place as your venue (an admin approves it). |
| `team_list` | Team members of your organizer (name, email, role). *(read-only)* |
| `team_add` | Add a team member by the email of their M account. Roles: admin, editor. |
| `team_remove` | Remove a team member by email. *(destructive)* |
| `events_publish` | Publish a draft or unpublished event. |
| `events_unpublish` | Take a published event off the apps (back to editable). *(destructive)* |
| `events_delete` | Delete a draft or unpublished event (cancel published ones instead). *(destructive)* |
| `events_duplicate` | Copy an event to a new date (a new draft; publish:true publishes it). Use for repeating events. |
| `events_attendees` | Counts of interested / going / checked in, plus first names only of people who chose to share them with you. Never profiles. *(read-only)* |
| `cohosts_invite` | Invite another organizer to co-host your event (by their organizer id or an email). Max 4 co-hosts. |
| `cohosts_inbox` | Co-host invitations you sent and received. *(read-only)* |
| `cohosts_respond` | Accept or decline a co-host invitation. |
| `cohosts_remove` | End a co-hosting (invitation id). *(destructive)* |
| `cohosts_list` | Hosts and co-hosts of an event. *(read-only)* |
| `posts_list` | Posts (updates) on an event, newest first. *(read-only)* |
| `posts_hide` | Hide (or show again) a post, usually an attendee post. Optionally report it to the M team with a reason. Main organizer or co-host. *(destructive)* |
| `posts_all` | All posts of your event incl. hidden and reported ones (attendee posts show First L. only). *(read-only)* |
| `posts_delete` | Delete a post. *(destructive)* |
| `live_get` | Live tools of an event: which widgets are on (announcement, agenda, polls, qa, mingle), mode, agenda with now/next, polls with results, questions (First L. or anonymous), mingle round status and counts. *(read-only)* |
| `live_settings` | Turn live widgets on/off and set them up. widgets {announcement, agenda, polls, qa, mingle: bool}; mode networking \| friendship \| dating (mingle grouping rules); announcement (one pinned line, "" clears); qa {anonymous, moderated}; mingle {groupSize 2-8, minutes 3-60, method smart\|random, spots [names], checkedInOnly}; agenda (same as live.agenda). |
| `live_agenda` | Replace the agenda (schedule). items: [{startsAt ISO, endsAt ISO optional, title, note optional, room optional}], up to 60. Attendees see Now / Next. |
| `live_poll_save` | Create or edit a poll (send pollId to edit). kind choice (2-10 options, multi for multiple choice) or rating (1-5 stars). results live \| closed (shown after closing) \| hidden (only you). open:true opens it now. pulse:true = one-tap rating poll "How is it going so far?", opened at once. |
| `live_poll_state` | Open, close or reset to draft a poll, and/or change who sees results (live \| closed \| hidden). |
| `live_poll_delete` | Delete a poll and its votes. *(destructive)* |
| `live_question` | Moderate an audience question: pin \| unpin \| answered \| unanswered \| hide \| show \| approve (pre-moderated questions). |
| `live_mingle_start` | Start a mingle round (ends the running one). mandatory (default true): everyone checked in (or going, if checkedInOnly is false) is put in a group, no joining; mandatory false: only people who tapped Join. Groups are smart (by mode: networking roles/needs, friendship interests, dating gender/preferences/age) or random, never repeating partners from earlier rounds. type groups (group number + meeting spot) or quest (icebreaker: each group gets a number or colour, quest number \| colour, "find the others with number 47", optional prompt for the group). Each person is told by push. Settings are saved as defaults. |
| `live_sets` | Live poll sets of an event (survey or quiz), with their questions and state (draft \| running \| ended). *(read-only)* |
| `live_set_save` | Create or edit a live poll set (send setId to edit; questions only before it starts). Guests answer one question at a time on their phone, always anonymously. mode survey (after answering they see that question's stats) or quiz (each question has correct options; right/wrong shown after the timer; at the end each phone shows score, place and a 4-letter code you can check in live.set_results). questions: [{ text, options: [2-6 texts], correct: [option texts or 0-based indexes] (quiz), multi, seconds 5-120 (default 20) }], up to 30. keepAnswers: keep individual answers after the event (default: deleted, totals kept). |
| `live_set_delete` | Delete a live poll set and its answers. *(destructive)* |
| `live_set_run` | Run a live poll set: start (opens question 1 with its timer; ends any other running set; starting an ended set again clears its answers) \| next (opens the next question, or ends after the last) \| close (closes the current question early) \| end. Returns the results. |
| `live_set_results` | Results of a live poll set: totals per option for each question; for a quiz the leaderboard (rank, score, seconds, code; never names). *(read-only)* |
| `live_mingle_end` | End the running mingle round now. *(destructive)* |
| `ratings_list` | Ratings of your events (stars, text, first name + initial), incl. hidden and reported ones. *(read-only)* |
| `ratings_report` | Report a rating text as unfair or abusive (hidden until reviewed). |
| `gratitude_create` | Send a thank-you card (optionally with a perk) to people who went to / checked in at an event. |
| `gratitude_list` | Your gratitude cards and how many were redeemed. *(read-only)* |
| `gratitude_redeem` | Mark a guest's card used (the code they show you). |
| `ads_quote` | Price and availability of promoting an event or place in a city for given ISO weeks. |
| `ads_create_draft` | Create a promotion DRAFT. Paying for it is done on socialevents.cz/business (the answer has the link). |
| `ads_list` | Your promotions and their status. *(read-only)* |
| `ads_stats` | Impressions and clicks of a promotion. *(read-only)* |
| `billing_status` | Your plan, trial and limits (read-only; plans are bought on the web). *(read-only)* |
| `claim_status` | Claim state of an organizer page (default: your own): unclaimed or claimed, and which routes a signed-in person could use. The claim itself needs a person signed in at socialevents.cz. *(read-only)* |
| `referrals_get` | Your referral program: you earn 30% of the net subscription revenue (after VAT and store fees) of people who sign up through your link. Returns your code, web and app links, sign-ups, paying people, earned / pending (30-day refund hold) / available / paid out per currency in minor units (cents), a per-month table and the first names of recent sign-ups. Never who paid what. *(read-only)* |
| `organizers_similar` | Organizers like you: same space (mreach/mlife), overlapping event categories, same city or country, with their recent and upcoming event counts and rating (from 3). Public information only. *(read-only)* |
| `billing_invoices` | Your invoices (owner/admin key). *(read-only)* |
| `billing_plans` | Plans and prices. *(read-only)* |
| `billing_start_trial` | Start the free Pro trial (once per business, no card). |
| `billing_redeem_promo` | Redeem a promo code for free Pro time. |
| `payouts_status` | Stripe payouts (Connect) status: connected, ready to sell paid tickets, missing details, your ticket fee percent. *(read-only)* |
| `payouts_onboarding_link` | A Stripe link where the owner/admin connects or finishes payouts (open it in a browser). |
| `payouts_dashboard_link` | One-time link to your Stripe Express dashboard (payouts, refunds, invoices). |
| `tickets_types` | Ticket types of an event with sold / held / remaining. *(read-only)* |
| `tickets_type_save` | Create or change a ticket type (send typeId to change one). price 0 = free. Price changes only affect new sales; currency is fixed once sold; quantity empty = unlimited. |
| `tickets_type_delete` | Delete a ticket type (archived instead when anything was sold). *(destructive)* |
| `tickets_sales` | Ticket sales of an event: per type sold / checked in / revenue, totals (gross, refunded, fee, net), approvals and waitlist counts. *(read-only)* |
| `tickets_orders` | Orders of an event (buyer and ticket holder names, items, amounts, status). Names are for check-in only. *(read-only)* |
| `tickets_refund` | Refund an order (owner/admin key): all of it, chosen tickets (ticketIds), or an amount. Money goes back through Stripe; refunded tickets stop working. *(destructive)* |
| `tickets_approve` | Approve or decline an order waiting for approval (approve true/false, optional message to the buyer). Approved paid orders get a pay link. |
| `tickets_waitlist` | Waitlist of an event (first name + initial, ticket type, position). *(read-only)* |
| `tickets_checkin` | Check in a ticket by its QR code text (MT1....) or ticketId; undo:true reverts. Answers valid / already_used / refunded / wrong_event / invalid. |
| `tickets_search` | Find tickets of an event by holder name (for manual check-in). *(read-only)* |
| `whoami` | Who this key belongs to and what it may do. *(read-only)* |

## Examples

- "Create a founders breakfast in Prague next Thursday 8:30–10:00 at Café Lounge and publish it."
- "How many people are going to my events this month, and which one has the most views?"
- "Post to everyone going to Saturday's board-game night: we moved to the upstairs room."
- "Add a 15 EUR early-bird ticket for 30 people to the March meetup."
- "Check in the ticket with code K7Q2."

## REST API

The same operations are available as REST: `POST https://socialevents.cz/api/v2/<op>` (for example
`/api/v2/events.create`), `GET /api/v2/tools` lists what your key may call. Docs:
[socialevents.cz/developers](https://socialevents.cz/developers).

## Support and privacy

- Docs: https://socialevents.cz/developers
- Support: https://socialevents.cz/support
- Privacy policy: https://socialevents.cz/privacy

## License

MIT for the contents of this repository (manifests, docs and skill). The server itself is hosted by M.
