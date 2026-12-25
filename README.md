# Planner: a family planner that runs on any device

A weekly planner I built for my household. It runs in the browser and installs on a phone like an app. Each person plans their own week, and the household sees only what each person chooses to show.

This repo is a design write-up. The application code is private because it handles real family data. Everything here is explanation and demo screenshots, with no code, credentials or real data.

**Live stack:** Next.js 15 (App Router) · React 19 · TypeScript · Supabase (Postgres, Row Level Security, Realtime, Auth) · Google Calendar API · Web Push · WebAuthn passkeys · Vercel

## Screenshots

From a demo build with invented people and made-up events. No real family data appears here.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/family.png" alt="Family day view with one lane per person; another member's block shows only as Busy"><br><b>Family day.</b> A lane per person. Solid is shared, dashed is busy, dotted is private.</td>
<td width="50%" valign="top"><img src="docs/week.png" alt="Personal week view with colour-coded blocks"><br><b>My week.</b> Blocks coloured by role, with tasks assigned to you on top.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/list.png" alt="Closed to-do list with six numbered items of ten"><br><b>Closed list.</b> At most ten, numbered and reorderable.</td>
<td width="50%" valign="top"><img src="docs/project.png" alt="Shared project with budget, planned and spent amounts"><br><b>Shared project.</b> Sections, costs and a budget.</td>
</tr>
</table>

## What it does

- **A week of time blocks.** Each block can carry a role (Professional, Athlete, Partner, Neighbor and so on) so the Sunday review can show where the week actually went.
- **Habits** that generate their own blocks each week.
- **A Closed list and an Open list.** Open holds everything you need to do. Closed holds at most ten things to focus on now. The cap is enforced in the database.
- **A shared household:** one family week with a lane per person, shared tasks, a shopping list, and projects with sections, items, costs and a budget.
- **Optional Google Calendar sync** in both directions, plus an opt-in way to share only your busy time.
- **A Sunday review.** It computes coverage flags for the week, then asks Claude to write a short brief. A push notification arrives on Sunday morning.
- **Passwordless sign-in:** a one-time email link or code, then fingerprint or face sign-in with passkeys.

## Design decisions

Each section states the problem, what I chose, and why.

### 1. Privacy is a property of the server, not of the interface

A household planner has an awkward requirement. Everyone should see when the others are busy, but not necessarily why. A dentist appointment and a surprise party need different treatment.

Every block has one of three visibilities, set by its owner:

| Visibility | What the household sees |
|---|---|
| Private | Nothing. The block never leaves the server. |
| Busy | A grey "Busy" slot. The title, role and notes are masked. |
| Shared | Title and time. |

The rule lives in a single API route that returns the household's week. It is the only place that decides who sees what, and it applies the same rules to every client. If a screen is wrong, the data it receives is still correct. The route also handles two edge cases deliberately:

- A block assigned *to you* is always shown in full. Being handed a task is an intentional disclosure, whatever its visibility.
- Each person has a default visibility for new blocks, so privacy does not depend on remembering a toggle each time.

I considered letting the database enforce this alone with Row Level Security, and the data tables are protected by it. But "busy" is a *masked projection* of a row, not a yes/no on the row, and a policy can only allow or deny whole rows. So the masked view is built in one server route, and the database stays as the backstop for direct access.

### 2. Live updates without leaking rows

Supabase can stream row changes to the browser. It filters that stream with the same RLS rules, so one member can never receive another member's rows. That is correct, but it also means the stream cannot power a shared family view. I did not want to loosen the rules to get around it.

Instead, when your blocks change, your client sends a **content-free ping** on a per-household channel. It carries no title, no time and no id. Other members' clients debounce the ping for 200 ms and then re-fetch through the same server route as everything else. Visibility is therefore enforced exactly once, on read, and a ping can reveal only that "something changed".

The same channel tracks presence, so the Family page can show who is online. Changes that do not come from the interface, such as a Google Calendar pull or an auto-generated habit block, still trigger a ping. They are caught by the owner's own row-level change stream, which RLS already scopes to their rows.

### 3. Google Calendar in both directions, without surprises

- **Planner to Google.** Blocks push to the user's calendar when they choose to link them.
- **Google to planner.** Edits made in Google flow back through a push-notification webhook. The server uses Google's incremental sync tokens, so each webhook fetches only what changed. It only ever *updates* blocks that already carry a Google event id. It never creates or deletes blocks from Google's side, so a stray calendar entry cannot rewrite someone's week.
- **Time zones.** Times are read as local wall-clock values in both directions, so a server running in a different time zone cannot shift an event.
- **Self-healing.** If Google reports an expired sync token (HTTP 410), the server discards it and re-baselines. A daily job renews the watch channels before they expire.
- **Connection state is honest.** The stored connection is deleted only when Google definitively rejects the refresh token. A network blip is a temporary error, never a silent disconnect. When a connection really is dead, the user sees a reconnect banner.

### 4. Sharing availability from Google without sharing the event

Members can opt in to showing their *Google* calendar's busy time to the household. The server asks Google for start and end times and nothing else, using a field mask, so titles and descriptions never reach the server at all. Slots are returned as "Busy". Any Google event that is linked to one of the person's planner blocks is skipped, so a block marked Private cannot leak through its Google copy. A 20-second cache keeps a burst of live pings from turning into a burst of Calendar API calls.

### 5. A rule that must hold goes in the database

The Closed list's ten-item cap is a trigger, not a check in the interface. Two tabs, two devices or a bug in a client cannot exceed it. Finished items do not count, so ticking one off frees a slot. Concurrent inserts for the same person take an advisory lock first, which stops two simultaneous writes from both squeezing in as the tenth item.

Reordering is a single database function that renumbers a whole list in one statement. It runs with the caller's own permissions and touches only the caller's rows. The interface never sends a series of single-row updates that could interleave with another device.

### 6. Sign-in that survives mail scanners

Email links are single use. Corporate and consumer mail scanners often *open links before the person does*, which used them up, and people saw "link expired" on their first tap.

The fix is to make the emailed link harmless to open. It leads to a page that does nothing until a person presses **Sign in**, and only that press consumes the token. The same email also contains an eight-digit code, and the sign-in screen has a field for it, so a person can finish on another device or when a link fails.

The same incident exposed a second problem. The built-in mail sender allowed two emails per hour for the whole project, so a retry hit a rate limit. The app now sends from a real mail account with a higher limit, shows a resend countdown, and turns the raw rate-limit error into plain language.

After signing in, people can add a passkey and use fingerprint or face from then on. That path involves no email at all.

### 7. Small things that matter on a phone

- Default block length is 30 minutes and shifts with the start time, so a late-evening block is not accidentally an hour long.
- The planner grid uses pointer events, so dragging blocks works with a mouse or a finger.
- A reorder mode for lists, with a star to promote an item into the Closed list.
- Light and dark themes, with a theme toggle.
- It installs to the home screen as a web app, and a service worker delivers push notifications such as the Sunday review.

## Architecture

```
Browser / installed PWA
  │   React 19, Next.js App Router
  │
  ├── Supabase client ── Auth (email link/code, passkeys)
  │                   ── Postgres reads/writes under Row Level Security
  │                   ── Realtime channel: content-free pings + presence
  │
  └── Next.js route handlers (Vercel)
        ├── /api/household/week     the one place visibility is applied
        ├── /api/calendar/*         push, pull (webhook), incremental sync
        ├── /api/review             coverage flags, then a short brief from Claude
        ├── /api/passkey/*          WebAuthn registration and sign-in
        └── cron                    Sunday review push, nightly Google watch renewal
```

### Data model (simplified)

- `time_blocks`: owner, optional assignee, day, start and end, title, role, visibility, completed, Google event id
- `household_members`: household, user, display name, colour, role (owner or member), default visibility, opt-in to share busy time
- `households` and `household_invites`: single-use invite tokens
- `household_tasks`, `household_shopping_items`: shared lists
- `household_projects`, `…_sections`, `…_items`: shared projects with costs and a budget
- `list_items`: personal to-dos with `list` (open or closed) and `sort_order`
- `goals`, `contacts`: personal goals and relationship check-ins
- `user_google_tokens`, `google_calendar_channels`: Google connection and sync state
- `push_subscriptions` and stored passkey credentials

Row Level Security scopes each person to their own rows. Server routes that need to cross users, such as the family week, use the service role on the server only and do their own checks.

## How I work on it

- Each schema change is a dated SQL migration. It is written to be safe to re-run, with a note where it cannot be.
- Before shipping a data-integrity change I test it against throwaway users in the live database, including the failure cases, then delete them. For the Closed list that meant proving the cap, the lock, the reorder function and that other people's rows stay untouched.
- Fixes start by finding the actual cause. The sign-in problem looked like "links expire". The causes were scanners consuming links and a two-per-hour sender limit, and the fix addressed both.

## Contact

[LinkedIn](https://www.linkedin.com/in/nickshearin/)
