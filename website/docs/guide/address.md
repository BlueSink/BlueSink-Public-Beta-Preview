# The address page

Every address in the console — in the [Overview](overview.md)'s recent activity and last-24-hours
lists, in [Hunts](hunts-and-waves.md), in [Traffic](request-ledger.md), in Engagements, in
Attackers, in Active Defense, in Alerting, in Event Stream, and in the command palette — opens one
page at `/address/<ip>`. The active tab and request filters live in the URL (for example
`/address/192.0.2.12?tab=requests&method=POST`), so any link can be shared and the browser's Back
button works.

The existing quick-view drawer stays available for a glance (from Attackers cards and Live Ops
graph nodes) and includes an **Address Page** button to open `/address/<ip>`.

![The address page showing an AI-agent engagement, its totals, origin, reputation and what it hunted](../assets/screens/address.png)

## Heading and engagement actions

The heading shows the IP address, its [visitor kind](overview.md#what-a-visitor-is) (*AI agent*,
*hunter*, *research scanner*, *tool*, *browser*, or *unknown*), the victim detector's verdict
(*AI agent*, *under review*, or *none* — never decided by the console), a *listed* badge when the
outside-reputation snapshot lists it, whether it is **Returning** or **First time**, and first/last
seen timestamps.

When the address has an engagement, the heading carries its task state, live status, flag chip, and
the engagement's own actions — **Pause** / **Resume**, **Resolve** / **Reopen**, **Archive** /
**Restore**, and **Delete** — behind the exact same confirmations as the Engagements view (no
confirmation for pause, resolve or archive; two confirmations for delete). **Engagement view →**
opens `/engagement/<ip>` for Live Ops, findings and defender reports; **In Traffic →** opens the
full ledger filtered to that address.

## Totals strip

Six bounded figures across the rows still held:

- **Requests** — HTTP requests recorded in the request ledger for this address (with first seen).
- **Surfaces touched** — distinct decoy surfaces the address asked (with last seen).
- **Hunts** — requests that matched a hunt rule, with the distinct rule count.
- **Detections** — `DEFENSE_TRIGGER` events recorded against this address.
- **Cost inflicted** — estimated tokens served, counted from the bytes, as the Dashboard counts it.
- **Sessions** — 120-second activity bursts computed from the address's events.

## Details and what it hunted

**Details** shows:

- **Country** and **Network** from the shipped visitor-origins table (country-level only, never a
  city),
  or says plainly when the table is not loaded or does not cover the address.
- **Outside reputation** with its source (linked only when it is an `http(s)` URL) and snapshot
  date, saying whether the address is listed or not listed — or that no snapshot is loaded.
- **Return** — whether the address has been seen on more than one UTC day.
- **Client families** — every User-Agent family seen from this address with its count, each linking
  to Traffic filtered to that address and family.

**What it hunted** lists every hunt rule the address matched, most frequent first, with a bar,
match count, hunt class and CVEs, and an **advisory ↗** link where the rule cites an `http(s)`
reference. Clicking a hunt badge narrows the Requests tab below to that hunt.

## Signals, kill-chain coverage, and timeline

- **Signals & kill-chain coverage** displays every detector signal raised against the address
  (newest first, with count and score) and the engagement's 15-stage kill-chain bar and strip,
  matching the Engagements view.
- **Timeline** shows what was recorded in chronological order (earliest first, bounded to the
  latest 100 marks): first seen, the first time each surface was hit, the first time each hunt
  matched, verdict transitions (*under review* → *AI agent*), and posture escalations caused by
  this address.

## Tabs: Requests, Detections, and Sessions

The bottom card switches between three paged tabs (50 rows per page), fetched independently so
switching tabs or changing filters never reloads the address summary:

- **Requests** — filters by **Method**, **Surface**, and **Hunt**, with all filters kept in the
  URL. Clicking any row opens the request viewer inline and keeps expanded rows open across polls.
- **Detections** — every defence rule tripped by the address, with response level, weight, tool,
  and captured evidence.
- **Sessions** — activity bursts (120-second gap) with outcome, event count, token estimate,
  kill-chain stages, and duration.

## Ledger-only visitors and internal sources

- **Ledger-only visitors** (no semantic event and no engagement — common for commodity scanners
  and opportunistic hunters) get the same page with their totals, origin, outside reputation,
  client families, hunts, timeline, and filterable Requests tab. Both the heading and the Signals
  panel state plainly that the visitor raised no signal and has no engagement, and no engagement
  action buttons are shown.
- **Internal sources** — the deployment's own hosts — never open a page: the console refuses, and
  the page shows that refusal.

## Bounds

Each answer waits at most fifteen seconds. If the database is still reading when that runs out,
the page shows what it read and notes that it did not finish.
