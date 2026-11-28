# Decisions

Short records of choices that are expensive to reverse or confusing without the
reason. Newest last. Each says what was decided, why, and what it costs.

## 2026-10-22 — Signing in with a password, not a magic link

A self-hosted install may have no mail server, so an emailed link can leave the
owner locked out of their own app. The app therefore asks for one password, set
on the first visit, and stores only a scrypt hash with a random salt.

**Cost:** no password recovery by email. The server owner sets it with
`pnpm db:set-password`, which is a terminal away.

## 2026-10-22 — The cookie holds a random token; the database holds its hash

The browser gets a random token. The `sessions` table stores only its SHA-256,
so a stolen database cannot be turned into a sign-in, and signing out deletes
the row so a copied cookie stops working.

**Cost:** every request reads the session row. One row per request is cheaper
than a copy of the database being a set of working cookies.

## 2026-10-22 — The `Secure` flag follows the request, not the build

A home install is reached over plain HTTP on the local network; the same build
behind a proxy is HTTPS. Marking the cookie `Secure` on plain HTTP makes the
browser discard it, and the user is signed out on every request with no error.
So the flag is set when the request arrived over HTTPS, `X-Forwarded-Proto`
included.

**Cost:** on an install that is reachable over the internet without TLS, the
cookie is not protected. The README says HTTPS is the operator's job; the app
cannot do it for them.

## 2026-10-22 — `pnpm test` provisions its own database

A hand-made scratch database and a variable that was easy to leave stale cost an
agent an hour of thirty-eight failures that looked like broken code. Now the
test database has a default (`moneytracker_test`), the run creates and migrates
it, and a Postgres advisory lock keeps two runs apart. The name must end in
`_test` or `_e2e` so a stray variable cannot empty the development database.

**Cost:** the first run on a machine needs Postgres on `localhost:5432` and the
`moneytracker` role. Nothing else, and no setting to remember.

## 2026-10-22 — Recognising a bank export is data, not code

The importer knows a handful of column signatures (`packages/core/src/bank-exports.ts`).
A signature fills in the mapping and names the profile after the bank. Files
that are not recognised keep the old behaviour: guess from the column names, and
save whatever the user corrects.

A signature must be specific enough that it does not claim another bank's file,
because a false badge presets the sign of every amount. That is why the SoFi
card export is deliberately not recognised.

**Cost:** a new bank is a small entry in a table, not a feature; and a bank that
changes its columns falls back to the guess instead of breaking.

## 2026-10-23 — Rate limits per address, in memory

Sign-in, setup, password change and email change are limited per client
address: 20 tries in 5 minutes to sign in, 5 in 15 minutes to claim the first
password, 10 in 15 minutes to change either. A success clears the count.

The counters live in the server process, not in a table: the app runs one
process for one household, and a restart clearing them is cheaper than a
migration and a cleanup job.

The address is the first entry of `X-Forwarded-For`, which Next.js fills from
the socket only when the client did not send the header. Behind a proxy that
sets it, the limit follows the real client; directly exposed, a client can write
its own value and step around it. That is deliberate: the account pause (five
wrong passwords, fifteen minutes) is the defence against guessing, and this is a
guard on the machine's time. Making the header trustworthy would need a proxy
allow-list, which is a setting to get wrong on a home install.

**Cost:** one process per install. A deployment with several app instances
would count each instance separately; that is not the shape of this app.

## 2026-10-23 — Exports are a read; backups are a file

The account screen downloads the transactions as CSV (decimal amounts, one row
each) and as JSON (minor units, accounts, categories and split lines). Neither
touches the database, so an export can never change what it exports.

The full backup is `pg_dump` through `pnpm db:backup`: one gzipped SQL file,
named after the minute, written 0600, pruned to the newest fourteen. The
connection travels in libpq's environment variables rather than the command
line, because a password in `argv` is a password in `ps`.

A restore drops and recreates the schema, so it runs in one transaction with
`ON_ERROR_STOP`: a failed restore leaves the old database in place. The test
suite takes a backup and restores it on every run, because a backup nobody has
restored is a hope.

**Cost:** `pg_dump` and `psql` have to exist on the machine that runs the
commands. In the container the README gives the `docker compose exec` form
instead, which uses the tools in the database container.

## 2026-10-23 — Two-factor is TOTP, stored encrypted, with hashed recovery codes

The second factor is a six-digit code from an authenticator app (RFC 6238), not
an email or an SMS: a self-hosted install may have no mail server, and a phone
number is a third party in the sign-in path. The algorithm is thirty lines of
HMAC, so it is written here rather than added as a dependency.

The secret is encrypted with `ENCRYPTION_KEY` before it is stored and the
recovery codes are stored as SHA-256 hashes. A backup of the database is
therefore not a way in: without the key the secret is noise, and the codes are
gone. The cost is that two-factor cannot be turned on until the key is set; the
screen says so and refuses rather than storing a secret in the open.

A code is accepted for its own thirty-second step and one step either side, and
the last accepted step is kept on the user, so a code that was seen or used
cannot be used again. A wrong code counts as a failed sign-in and runs into the
same five-try pause as a wrong password.

The setup returns eight recovery codes once; only their hashes are kept, and
each is spent when used. They exist because a phone is lost at the worst time,
and a self-hosted app has no support desk to call.

## 2026-10-23 — Alerts are checked by a command, deduplicated by the fact

The app has no scheduler: the sync already needs `cron`, and alerts use the same
door. `pnpm db:check-alerts` looks at budgets, connections, large charges and
subscriptions, stores what it finds, and posts the new ones to
`ALERT_WEBHOOK_URL`. Running it twice is free.

Every alert carries a key built from the fact it describes — the budget, month
and level; the connection and the moment of the failed attempt; the
transaction; the subscription and the new price; the subscription and the due
date. A unique index on `(user_id, dedupe_key)` means the checker does not have
to remember what it said, and a restarted or replayed run cannot double a
sentence. A fact that changes (a worse budget, a new failed attempt, another
price) is a new key, and speaks again.

The webhook is one plain-text POST with a summary and a link, plus the
`Title`, `Tags` and `Click` headers ntfy reads. Discord and Slack need their
own JSON shape; a relay script is a smaller thing to maintain than a setting
per service, and the alert is in the app either way. Deliveries are attempted
five times and the error is kept on the row, so a quiet phone is visible in the
inbox rather than lost.

**Cost:** nobody is told about anything until cron runs, and a webhook URL is
in `.env` rather than the database — one household, one process, and the token
stays out of the backups.

## 2026-10-23 — A webhook gets a summary, not a statement of your finances

The usual webhook is a topic on public `ntfy.sh`, so the message is readable by
the service and anyone who learns the topic name. Sending "Acme Store: $1,204"
there would hand a third party the merchant, the amount and the date. The
webhook therefore carries only the kind of event — a budget needs attention, a
connection stopped syncing, a large transaction was posted, a recurring charge
needs attention — and a link into the app. The inbox keeps the full sentence.

**Cost:** the notification is less useful on its own; the person has to open the
app to see which budget or which charge. A private topic or a self-hosted ntfy
is still the recommendation, because the topic name is the secret even when the
message is dull.

## Deferred upgrades

Known and deliberately not done yet. Do them on their own, before the release
that removes the old behaviour — not in the middle of a feature.

- **Next.js 16: `middleware.ts` is deprecated in favour of `proxy.ts`.** The
  build warns on every run. The current file only checks the session cookie and
  the rename does not change behaviour, so it can wait; when it is done, rename
  the file and export `proxy` instead of `middleware`, then confirm that the
  login redirect still works and that a stale cookie does not bounce.

## 2026-10-25 — CSRF protection via SameSite=Lax, not tokens

The session cookie is `SameSite=Lax`, which prevents cross-origin POST requests
from carrying the cookie. This stops most CSRF attacks: a malicious page cannot
submit forms to the app and have them authenticated.

`SameSite=Lax` does not protect against attacks from subdomains of the same
site (e.g., if an attacker controls `evil.yourdomain.com`). A full CSRF token
system would cover that case, but it adds complexity (token generation, storage,
validation on every form) that is disproportionate for a single-user self-hosted
app where subdomain attacks are unlikely.

**Cost:** an attacker who controls a subdomain could perform authenticated
actions. In the expected deployment (a home server with no subdomains, or a VPS
with the app on its own domain), this is not a realistic threat.

## 2026-11-04 — A public MoneyTracker landing page in front of the finance app

The root route is a public, MoneyTracker-specific product landing page. The
existing finance overview moved to `/overview`; route groups give the landing
page and finance app separate shells without discarding any finance routes or
authentication.

Three.js is confined to a client-only dynamic hero import. Native CSS, pointer
events and scroll handlers cover the other effects, so GSAP is not needed. All
imagery and copy describe MoneyTracker accounts, categorization, cash flow,
budgets and goals; the page contains no placeholder designer content.

**Cost:** overview links and end-to-end fixtures use `/overview`, and the public
landing artwork under `/images` bypasses the session gate just like the icons.

## 2026-11-14 — One product design system with two color schemes

The finance app adopts the landing page's Space Grotesk and IBM Plex Mono
typography, lime accent, fine borders and layered surfaces. Semantic CSS tokens
in `globals.css` provide light and dark variants from the OS preference. Shared
`finance-*` primitives carry the system into cards, statistics, navigation,
forms and account settings; a `PageHeader` supplies a common heading rhythm.

The finance shell stays data-first. Category colors still come from their
stored values and palette helpers, semantic success/warning/error colors stay
distinct, and Three.js remains confined to the marketing hero. No component
framework, theme provider or new dependency is added.

**Cost:** older finance screens can still contain local Tailwind surface colors
until the dashboard and workflow refinement phases migrate them. Both color
schemes and desktop/mobile navigation placement are covered by Playwright.

## 2026-11-14 — Shared finance chart presentation

Dashboard charts keep Recharts and their existing data contracts. Shared axis,
legend and tooltip primitives in `components/charts/chart-ui.tsx` apply the
finance typography, borders and surfaces. Cash flow uses green for income, rose
for expenses and violet for net; net worth uses the accent area/line treatment.
Category colors still come from stored values and palette helpers, never from
chart position or theme.

Numeric summaries and table alternatives remain beside the charts. The net
worth visualization changes from a plain line to an area/line chart without
changing its points, and spending/cash-flow legends use theme-readable text
instead of category-colored labels.

**Cost:** chart presentation is shared but chart composition stays local.
Playwright covers every chart route, overflow on all viewports and the actual
spending tooltip on desktop.

## 2026-11-14 — Finance workflows use the same visual contract

Transactions, review, rules, imports, connections, budgets, goals,
subscriptions and alerts now use the shared page hierarchy, surfaces, inputs,
buttons, badges and notices. Compact `finance-input--small`,
`finance-button--small` and `finance-button--tiny` variants keep dense editing
rows compact instead of applying login-sized controls everywhere.

This is a presentation migration only. Existing labels, roles, IDs, button
names, conditional rendering, keyboard shortcuts, API payloads, list ordering
and toast positioning are unchanged. Specialized category menus, read/unread
alerts and safe-area-aware undo toasts retain their own behavior and semantics.

**Cost:** a few workflow-specific visual states remain intentionally distinct.
Playwright covers all workflow behavior plus every page in both color schemes
at phone, Pixel and desktop widths.

## 2026-11-15 — SimpleFIN addresses are HTTPS-only

SimpleFIN setup and access URLs must use HTTPS. The previous loopback exception
accepted plain HTTP for `localhost` and `127.0.0.1`, so whether an address was
secure depended on its hostname rather than its transport. The adapter now
rejects every non-HTTPS claim or access URL.

A 404 from the claim request means the setup token expired or was revoked, and
the error tells the user to create a new token. A 403 still means the token was
already claimed, with guidance to revoke it.

**Cost:** the adapter tests keep HTTPS access URLs and lower them only in the
test fetch shim. A plain-HTTP SimpleFIN server, including one on loopback, is no
longer accepted.

## 2026-11-17 — Keyword suggestions and user categories

Many uncategorized merchants say what they are in their name ("UBER *TRIP",
"MTA*NYCT PAYGO", "JOES DELI"). A new pipeline step after the bank category
matches a fixed keyword table and suggests a default category, stored with
source `keyword` and a reason that names the keyword. The confidence is 0.6, so
a suggestion never confirms itself: it pre-fills the review inbox, where one
tap (or "Confirm all suggestions") locks it. Keywords point at category slugs,
which never change, so renaming a default category keeps its suggestions. The
step is deterministic and needs no provider, so it comes before the optional AI
step.

Users can add their own categories (top level, or one level under a spending
or income group), and rename or recolour any category. Default categories
cannot be deleted. Deleting a user category moves its transactions and split
parts to a category the user picks (Uncategorized by default, which unlocks
them and sends them back to review), removes its rules and budgets, and lifts
its children to the top level.

**Cost:** the keyword table is English and US-centric, and a short keyword can
misfire on an unrelated merchant; those cost a correction, which merchant
memory then remembers. Custom categories have no keyword suggestions of their
own; rules and merchant memory cover them.

## 2026-11-17 — Transactions by day and by week

The transactions page can group its rows by day or by week (`?view=day` or
`?view=week`), with a heading per group showing the number of transactions,
money out and money in. Grouping uses the posted plain date, so a transaction
stays on the day the bank posted it. Weeks run Sunday to Saturday, like a US
calendar; `weekStart` takes the first weekday as a parameter if that ever needs
to change. Transfers are listed in their group but never counted in its totals.
Pending transactions get a group of their own at the top. A grouped view loads
up to 500 rows instead of 100, so the oldest week is less likely to be cut off.

**Cost:** totals cover the rows shown, not the whole history; with more than
500 rows in the filter, the oldest group can be partial.

## 2026-11-24 — A failed sync keeps its place, and SimpleFIN errors say more

A failed sync used to erase `lastSyncedAt`. The next sync then had no starting
point and asked SimpleFIN for the whole history, in several 45-day requests in
a row: heavier, slower and more likely to fail again, so one bad night (an HTTP
503 on 2026-11-15) kept the connection failing for days. A failure now keeps
the moment of the last successful sync; only `status` and `lastError` change.

The SimpleFIN adapter retries a request twice (after 2 and 10 seconds) when the
network fails or the server answers 5xx, including the 52x codes of the proxy in
front of SimpleFIN. A 403 (access revoked) and a 429 (asking too often) are not
retried. When the retries run out, the error names the days asked for, the
`Server` header, and the first 200 characters of the body, with markup and
anything credential-like removed, so a failing sync can be told apart from a
failing SimpleFIN or a failing network on the machine the app runs on.

**Cost:** a sync during a real outage takes up to 12 seconds longer per request
before it gives up.

## 2026-11-28 — The app syncs its bank connections by itself

The sync used to be a command for the host's cron (`pnpm db:sync`). An install
without that cron line never synced, and nothing said so: transactions simply
stopped arriving. The app now runs its own scheduler from `instrumentation.ts`.
Every 15 minutes it syncs each connection whose `refresh_hours` (a day for
SimpleFIN) has passed since its last successful sync. A connection that failed
waits six hours before the next attempt, so a provider outage is not met with
a request every 15 minutes; the wait is kept in memory, so a restart tries once
at once.

Scheduled syncs, "Sync now" and the cron command share a Postgres advisory lock
(transaction-level, so a crashed process frees it). A scheduled check skips
while the lock is held; a manual sync waits for it. `AUTO_SYNC=false` turns the
scheduler off. The end-to-end suite runs with it off.

**Cost:** the scheduler lives in the app process, so a second app process
would run a second scheduler. The lock keeps them from syncing at the same
time, and only one install process is supported anyway.

## 2026-11-28 — Safe to spend

The overview opens with one number: what can still be spent this month.

    expected income   the larger of this month's income so far and the average
                      of the last three months that had income
  − spent             posted spending this month, refunds netted
  − pending           pending charges (money already gone, not yet posted)
  − bills still due   recurring charges (not dismissed) expected from today to
                      the end of the month
  − set aside         what each unreached goal with a deadline needs per month
  = safe to spend     shown as "over by" when negative; per day = safe ÷ days
                      left, today included

Every part is shown under "How this is worked out", so the number is never a
mystery. Transfers and card payments are never spending.

**Why the larger of this month and the average:** early in the month little
or no pay has arrived yet, so this month alone would say "over" on the 2nd; the
average covers that. Once this month's pay is above the average, the real
figure is used. Months with no income are left out of the average, so a new
install with one month of history is not divided by three.

Recurring detection now also runs when the overview loads, as it already did
on the subscriptions page, so the bills are current without a visit there.

**Cost:** money moved to savings for a goal this month is still set aside in
full (the app cannot tell a goal deposit from any other transfer), and a past
month shows no card, since it has no "rest of the month".
