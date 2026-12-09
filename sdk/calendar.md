# SDK: Calendar bookings

A page can show its owner's free times and take bookings on the owner's Google Calendar. Access via `sdk.calendar`
(its code loads on the first call, so pages that never book pay nothing).

**What is fixed on the server, whatever the page's code does**

- Only the page's **owner** turns it on, for that one page, with their own connected calendar and their limits.
  Editors, viewers and Agent tokens cannot turn it on or change the limits. An owner or admin of the page's workspace
  can turn it off, see who booked and cancel a booking, and nothing else.
- Visitors get **free times only**, inside those limits. Never what the owner is busy with, never outside the window.
- **Who can book** is the owner's choice, `who_can_book` in the limits:
  - `"anyone"` (the default): on a page people open without an account (public, or past its password), a visitor
    books with a **name and an email they type**. No account, no code. Like Calendly.
  - `"confirmed"`: a booking needs a **proven email**: a signed-in account, or a visitor who confirms their email
    with a 6-digit code (the SDK shows that step by itself).
  A page only its workspace or the people it is shared with can open is not affected: everyone there is identified.
- **The invitation goes to one address and nowhere else**: the booker's proven email, or the single `email` they
  typed. A list, separators, a display name, or any other recipient field (`emails`, `guest_email`, `attendees`,
  `to`, `cc`, `bcc`…) is refused with `400`. Someone with a proven email books as that email: a different `email`
  is refused, never swapped in.
- Ceilings (`429 BOOKING_LIMIT_REACHED`, with a `reason` and a `hint`): 3 upcoming bookings per email on a page,
  5 an hour per email, the owner's bookings per day, per-network and per-workspace limits. Tighter for a typed
  (unproven) email: 2 upcoming per email on a page, 3 a day per email across the instance, 20 a day per page,
  3 an hour and 6 a day per network.
- Someone who booked without an account gets a `cancel_token` in the answer, **shown once**: it cancels that one
  booking (`sdk.calendar.cancel(id, { cancelToken })`). Offer "cancel this booking" on your confirmation screen;
  after a reload they cancel from Google's invitation email instead.
- Off for a workspace until the instance's operator turns on the feature `calendar.bookings` for it (Admin →
  Features). While off everything here reads as not set up: `enabled: false`, `owner.available: false`.
- It stops by itself (`enabled: false`, `409 BOOKINGS_CLOSED`) when the owner turns it off, disconnects the calendar,
  leaves the workspace, or the page gets a new owner.

## One-time setup (the owner)

1. Connect the calendar: `GET /v1/workspaces/{ws}/calendar` returns `connect_url`. The owner opens it in the browser,
   signed in to ShareOut, and allows both permissions (see when I'm busy; keep bookings in a "ShareOut" calendar).
2. Turn bookings on for the page, as the owner (their page session, or their own ShareOut token; not an Agent token):

```js
await sdk.calendar.enable({
  time_zone: 'America/Argentina/Buenos_Aires', // required
  title: 'Intro call',                         // required: the meeting's name in both calendars
  slot_minutes: 30,            // 10 to 240, default 30
  days: [1, 2, 3, 4, 5],       // 0 = Sunday … 6 = Saturday, default Monday to Friday
  day_start: '09:00', day_end: '17:00',
  days_ahead: 14,              // 1 to 59
  min_notice_minutes: 120,     // 0 to 10080
  max_per_day: 8,              // 1 to 50
  who_can_book: 'anyone',      // 'anyone' (default: name + email, no code) or 'confirmed' (proven email first)
});
// REST: PUT /v1/data/{artifact}/calendar with the same JSON; DELETE turns it off (sdk.calendar.disable()).
```

`sdk.calendar.status()` tells the owner what is missing: `owner.connected`, `owner.why`, `owner.hint`, `owner.connect_url`.

## A booking page

```js
const sdk = new ShareOut();
const status = await sdk.calendar.status();            // { enabled, settings, viewer: { can_book, needs_email } }
if (!status.enabled) return showClosed();              // say "not taking bookings right now"

const { slots, time_zone } = await sdk.calendar.slots();   // [{ start, end }] in UTC; show them in the visitor's zone
// …the visitor picks one and types their name (and an optional note)…
// viewer.needs_email: no proven email, and the owner lets anyone book → ask for the email in the same form.
try {
  const { booking, cancel_token } = await sdk.calendar.book({ start: slot.start, name, note, ...(status.viewer.needs_email ? { email } : {}) });
  showDone(booking, cancel_token && (() => sdk.calendar.cancel(booking.id, { cancelToken: cancel_token })));  // Google already emailed the invitation
} catch (e) {
  if (e.code === 'SLOT_TAKEN') return reloadSlots();   // someone was faster: read the free times again
  if (e.code === 'BOOKING_LIMIT_REACHED') return show(e.hint);   // in the visitor's language: map e.reason to your own words
  if (e.code === 'BOOKINGS_CLOSED') return showClosed();
  throw e;
}
```

- `viewer.needs_email` true: one form with name, email and note, then `book({ …, email })`. Do not ask twice and
  do not build a code step. `viewer.can_book` true: they have a proven email, leave `email` out.
- Neither (the owner chose `"confirmed"`): leave `email` out; the visitor sees the built-in "Confirm your email" step
  on their first `book()` and the booking is then sent again by itself. Build nothing for it.
- `book()` sends one `idempotency_key` per call. Pass your own `idempotencyKey` if your code retries after a network
  error: the same key from the same person returns the same booking, never a second one.
- Render names and notes with `textContent`, never `innerHTML`.

| Call | Who | Returns |
|------|-----|---------|
| `sdk.calendar.status()` | anyone who can open the page | `{ enabled, settings, viewer }` (+ `owner` for the owner) |
| `sdk.calendar.slots({ from, to })` | anyone who can open the page | `{ time_zone, slot_minutes, from, to, slots }`; `from`/`to` only narrow the owner's window |
| `sdk.calendar.book({ start, name, email?, note })` | a signed-in person, a confirmed email, or (who_can_book `anyone`) a visitor who types `email` | `{ booking: { id, start, end, status, title, time_zone }, cancel_token? }` |
| `sdk.calendar.mine()` | the same | the caller's own bookings on this page |
| `sdk.calendar.cancel(id, { cancelToken }?)` | the person who booked (with their `cancel_token` when they have no account), the page's owner, or an owner or admin of its workspace | `{ booking, calendar_event }`; Google emails the cancellation from the owner's calendar. `booking.cancelled_by` is `booker`, `owner` or `admin` |
| `sdk.calendar.bookings()` | the page's owner and editors, and the workspace's owners and admins | every booking with `name`, `email`, `note` |
| `sdk.calendar.enable(settings)` | the page's owner only | `{ enabled, settings }` |
| `sdk.calendar.disable()` | the page's owner, or an owner or admin of its workspace | `{ enabled: false }`; bookings already made stay |

## REST and errors

`GET|PUT|DELETE /v1/data/{artifact}/calendar`, `GET …/calendar/slots?from=&to=`, `POST …/calendar/bookings`
`{ start, name, email?, note?, idempotency_key }`, `GET …/calendar/bookings[?mine=1]`, `DELETE …/calendar/bookings/{id}`
(body `{ cancel_token }` for a booking made without an account),
and the code step `POST …/calendar/_guest/code` `{ email, name }` → `POST …/calendar/_guest/verify` `{ email, name, code }`.

| Status | `code` | What to do |
|--------|--------|------------|
| 400 | `VALIDATION_ERROR` (`param: "email"`) | One plain address is needed (or, with a proven email, none or the same one) |
| 401 | `VERIFY_EMAIL_REQUIRED` | The owner asks for a confirmed email: run the code step (the SDK does), then send the booking again |
| 403 | `OWNER_ONLY` | Only the page's owner turns bookings on or changes the limits (it uses their own Google Calendar). Turning them off, or cancelling someone's booking: the owner, or an owner or admin of the page's workspace |
| 409 | `NOT_CONNECTED` | The owner opens the `connect_url` in the hint first |
| 409 | `BOOKINGS_CLOSED` | The page is not taking bookings; only its owner can open them again. The code step (`…/calendar/_guest/code`) answers the same while it is closed |
| 409 | `SLOT_TAKEN` | Read the free times again and offer another one |
| 409 | `IDEMPOTENCY_KEY_REUSED` / `BOOKING_IN_PROGRESS` | Use a new key for a new booking / ask again in a few seconds |
| 429 | `BOOKING_LIMIT_REACHED` | Show `hint`; `reason` is `email_page`, `email_hour`, `email_day`, `page_day`, `day_full`, `network`, `network_anon`, `email_tries` or `busy` |
| 502 | `CALENDAR_UNAVAILABLE` | Google could not be reached; try again in a minute |

## By chat: MCP and the assistant

The same capability without writing code, for a signed-in person (the ShareOut connector in Claude or ChatGPT, the
assistant in the web app, and the assistant in the person's private Telegram chat). Same rules as the routes above.

| Tool | Who | What it does |
|------|-----|--------------|
| `calendar_status` `{ artifact_id? , workspace_id? }` | a member (workspace); anyone who can open the page (page) | Workspace: `available`, `connected`, and `connect_url` when not connected. Page: `enabled`, `settings`, and for its owner `why` / `hint` / `connect_url` |
| `set_page_bookings` `{ artifact_id, enabled?, time_zone?, title?, slot_minutes?, days?, day_start?, day_end?, days_ahead?, min_notice_minutes?, max_per_day?, who_can_book?, confirm_token? }` | on and limits: the page's owner only; off: the owner, or an owner or admin of the workspace | Turns bookings on (the first time only `time_zone` is needed; `title` defaults to the page's name, the rest to the defaults above), changes only the limits sent, or turns them off with `enabled: false`. Two steps over MCP (`confirm_token`) |
| `page_free_times` `{ artifact_id, from?, to? }` | anyone who can open the page | Free times inside the owner's limits, nothing else |
| `list_page_bookings` `{ artifact_id }` | the page's owner and editors, and the workspace's owners and admins | Every booking with `name`, `email`, `note` (personal data: for them only) |
| `cancel_page_booking` `{ artifact_id, booking_id, confirm_token? }` | the page's owner, or an owner or admin of the workspace | Cancels one booking; Google emails the person who booked, from the owner's calendar. Two steps over MCP (`confirm_token`) |

- **Connecting the calendar is the person's own step, in a browser.** No tool can do it: `calendar_status` and
  `set_page_bookings` return `connect_url`; the person opens it signed in to ShareOut and allows both permissions.
- **Both changes ask first.** Over MCP `set_page_bookings` (on, new limits and off alike) and `cancel_page_booking`
  change nothing on the first call: it says what would change and returns a `confirm_token`; call again with it once the
  person said yes. For `set_page_bookings` that is the page, on or off, the limits as they will be stored and, on a
  public page, that anyone with the link will see when the owner is free. For a cancellation: whose booking, on whose
  page, and that Google emails them a cancellation. In the assistant both are a card the person taps.
- **A workspace owner or admin who does not own the page** can turn its bookings off, see who booked and cancel a
  booking (the cancellation still goes out from the owner's calendar, and the Activity log names the admin). They
  cannot turn bookings on or change the limits: that uses the owner's own Google Calendar. Not for a page inside a
  restricted folder, and never for a plain member or an External member.
- **Nothing books for someone else.** The invitation goes to one address, the booker's own, from the page itself.
- Not offered to Agent tokens, to a connection an organization set up automatically (auto-connect), or in a Telegram
  group. Where the workspace has no Google Calendar (`calendar.bookings` off) every tool answers that it is not set up.

A ready-made page that does all of this: the `agenda` template (`use_template`), whose owner connects the calendar and turns bookings on from a card on the page itself ([api/blocks.md](../api/blocks.md)).

Not there yet: a settings screen (Connectors), the workspace routes (`/v1/workspaces/{id}/calendar…`) in the OpenAPI
file (the page routes above are there), and a human check (Turnstile) on bookings
without an account (the limits above are what bound them). Requires the instance to have a Google client
(`GOOGLE_CALENDAR_CLIENT_ID` or `GOOGLE_DRIVE_CLIENT_ID`) and the workspace to have the feature `calendar.bookings` on.
