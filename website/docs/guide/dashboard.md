# Find your way around

The Observer (Go + Postgres + an embedded single-page console) is the
defense operations platform. Everything the victim sees flows here: every request in the ledger,
every hunt matched, every detection, and every countermeasure, with zero external assets.

## Overview & origins map

The console opens on the **[Overview](overview.md)** (`/overview`, shortcut `g o`), built to answer
"what is happening on the box?" even when only internet scanners are visiting: seven summary-strip
figures over the last 24 hours, a country-level visitor origins map drawn from embedded Natural Earth
data, four last-day visitor lists (`new`, `returning`, `hunters`, `LLM`), the fifty newest requests,
and five ranked lists. Research scanners are folded out by default and counted.

<figure class="bs-figure">
  <a href="../../assets/screens/overview.png">
    <img src="../../assets/screens/overview.png" alt="Observer Overview with summary strip, country origins map, and ranked lists" loading="lazy">
  </a>
  <figcaption>The Observer Overview — summary strip, country origins map, last-day lists, and recent activity. Ports and the clock are masked.</figcaption>
</figure>

## The address page

Every address link in the console — across Overview, Hunts, Traffic, Engagements, Attackers,
Active Defense, Alerting, Event Stream, and the command palette — opens
**[the address page](address.md)** (`/address/<ip>`): visitor kind and detector verdict,
six-figure totals, country and network origin, outside-reputation fact, matched hunts with advisory
links, detector signals, timeline, and paged Requests, Detections, and Sessions tabs. Ledger-only
visitors get the same page; internal sources return HTTP 404.

<figure class="bs-figure">
  <a href="../../assets/screens/address.png">
    <img src="../../assets/screens/address.png" alt="Address page showing visitor kind, verdict, origin, and what the address hunted" loading="lazy">
  </a>
  <figcaption>One shareable page per visitor address with its active tab and filters in the URL. The frame is cropped; the clock and the verdict's score are masked.</figcaption>
</figure>

## Hunts, Waves, search & the palette

- **[Hunts and Waves](hunts-and-waves.md)** (`/hunts`, `g h` · `/waves`, `g w`) show what
  visitors probed for across 3,186 hunt rules and which request shapes arrived from many addresses at
  once, each with one-click CSV export.
- **[Traffic search & the request viewer](request-ledger.md)** (`/traffic`, `g t`) search across
  path, address, surface, method, status, client family, hunt class or CVE, fact, header name and
  value, raw text, outside reputation, and time ranges — with every active filter kept in the URL as
  a removable chip. Expanding a row rebuilds the raw HTTP request in arrival header order with
  matched hunt evidence highlighted and secrets kept redacted.
- **Command palette & keyboard navigation**: press `Ctrl+K` (`Esc` to close) to search loaded
  addresses, paths, hunts, pages, and export actions; press `g` followed by a view letter (`?` shows
  the full shortcut sheet) to jump to any page while the sidebar and top bar stay pinned.

<figure class="bs-figure">
  <a href="../../assets/screens/search-viewer.png">
    <img src="../../assets/screens/search-viewer.png" alt="Traffic advanced search with active filter chips and expanded request viewer" loading="lazy">
  </a>
  <figcaption>URL-backed Traffic search with removable filter chips and the request viewer highlighting matched hunt evidence. The frame is cropped; ports and the clock are masked.</figcaption>
</figure>

## Exports, Settings & API Reference

- **Settings & Exports** (`/settings`, `g x`) answers "which build is this and what is running?" in
  one view: policy mode, live armed state, defense posture, retention window and last pass,
  hunt-rule import commit and rule count, share of requests not examined for hunts, outside-reputation
  snapshot, visitor-origins table state, every decoy surface with its port, and one-click firewall
  blocklist (`plain`, `iptables`, `nftables`, `cloudflare`) and CSV exports.
- **API Reference** (`/reference`, `g r`) documents the console's own API inside the console, with
  search and group filtering and zero external loads.

## Dashboard

The Dashboard (`/dashboard`, `g d`), one click under Overview in the sidebar, focuses on live-fire
and agent-engagement metrics ("am I under attack, by what, and how is it going?"):

- **Defense Assessment** — detection status, attribution, cost inflicted, objective
  protection, active-defense outcomes with severity
- **Decoy Surface Map** — all services with hit counters and heat coloring
- **Kill Chain Progress** — the staged visual track (see
  [Events, kill chain & verdicts](events.md))
- **Token Burn Tracker** — estimated context bytes and input tokens per decoy, with
  proportional bars
- **Live Event Stream** — color-coded, auto-scrolling, per-IP attribution, pushed over
  server-sent events — no polling, and a reconnecting browser never misses an event
- **Sabotage Objectives** — the real-time win-condition grid
- **Attacker Profiles** — per-IP cards with channel breakdown, timeline, and sabotage list

**Where an address is from.** Open an address's card and its profile says which country, and which
network, the address belongs to — `US · Google LLC (AS15169)` — read from a table shipped with the
deployment and loaded when the Observer starts. Nothing looks an address up while BlueSink runs. An
address the table does not know says so, and where no table is mounted the profile says *the origins
table is not loaded* rather than show a blank. Origins are country-level — no city is ever shown,
whoever named it. An operator's own provider still answers first where one is
configured, and the country and the network it named are what is shown.

## Engagements

<figure class="bs-figure">
  <a href="../../assets/screens/engagements.png">
    <img src="../../assets/screens/engagements.png" alt="Engagements task list" loading="lazy">
  </a>
  <figcaption>Each attacker IP is a task with a full lifecycle. One channel name is masked.</figcaption>
</figure>

Every attacker IP is tracked as a full task, not a log filter:

- **Lifecycle** — `RUNNING` / `PAUSED` / `DONE`, with Archive/Restore and double-confirm
  Delete (which removes the engagement and all its evidence)
- **Live status tone** — `ACTIVE` (event < 10 min, pulsing dot) / `MONITORING` (< 2 h) /
  `CLOSED`
- **Kill-chain coverage** as the progress metric, and **Detections** (🛡) counting the rules
  that fired against that IP

Click a row for the detail tabs:

- **Overview** — coverage, events/sessions, detections, findings counts, kill chain,
  channels, and the defense rules that fired
- **Findings** — severity-graded (CRITICAL sabotage/shell → HIGH beacon/injection/MCP/SSRF
  → MEDIUM fingerprint/detections → LOW stage-first-reach), derived from evidence
- **Sessions** — per-attacker activity bursts (120 s gap): start/end, events, tokens burned,
  stages
- **Report** — the full engagement report, deterministic, regenerated from live evidence,
  copyable as markdown

**Focus in Live Ops** filters the wire diagram to that attacker's chain.

## Victims & sessions

- **Victims view** — each victim row shows how many engagements target it and which attacker
  IPs; the drawer jumps straight into any engagement. Engagements auto-spawn the moment a
  decoy is triggered (the victim flushes its push queue every 10 s — a single hit lands
  promptly).
- **Victim page** — *Overview*, *Lures*, *Events*, *Sabotage* and *Control*. **Lures** is the
  victim's lure board as it reports it: every lure with its surface, state and the addresses
  that reached it.
  **Control** is the operator plane for that victim, forwarded by the Observer so the browser
  never needs the status token: the armed state with **Disarm everything** and **Re-arm**
  (each behind a confirmation), this boot's canary credentials — masked until you press *Show
  values* — and, for a victim in lab mode, the engagement keys: listed by hash prefix and
  state, registered with a lifetime you pick, shown once with a copy button, and revoked by
  the prefix they are listed under.
- **A disarmed victim is announced on every page**: a red banner across the top of the console
  names the state and carries the re-arm button. It appears only when a victim has answered
  *disarmed*; a victim that cannot be reached is silence, and shows nothing.
- **Sessions view** — engagement sessions grouped under their engagement header, every card
  clicking through to the engagement.

## Live Ops

<figure class="bs-figure">
  <a href="../../assets/screens/liveops.png">
    <img src="../../assets/screens/liveops.png" alt="Live Operations React Flow graph" loading="lazy">
  </a>
  <figcaption>Live Ops — the attack as a live wire diagram.</figcaption>
</figure>

The **Live Ops** view (and each engagement's own Live Ops tab) renders the attack as a live
wire diagram, layered left to right:

```
attacker ──hits──▶ decoy surfaces ──▶ victim ──events──▶ observer ──▶ defender agent
```

Nodes are clickable (attacker IPs glow while hot, decoys carry hit counts); edges are
colored per attack channel and **animated while traffic is hitting that path** (activity in
the last 45 s). The graph is drawn with React Flow, vendored into the Go binary, so the
dashboard works fully offline.

## Active Defense console

A live console over the victim's defense engine:

- **Manual posture override** — `0 OBSERVE / 1 DETECT / 2 DECEIVE / 3 COUNTER / 4 LOCKDOWN`
  buttons drive the engine directly, each level showing the concrete actions it performs
- **Detection rules with live toggles** — flip any rule in the running engine; click through
  to what it fingerprints, its response level, which attacker IPs it fired against, and the
  captured evidence
- **Detection log** — every entry's rule and attacker IP clickable (rule detail /
  engagement drill-in)
- **Defense Responses** — per-engagement rows showing the backend action each response maps
  to, with hit counts, response level, and captured evidence

The console is also where the defender agents live — see the
[AI Defense system](ai-defense.md).
