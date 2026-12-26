---
template: home.html
hide:
  - toc
---

AI pentesting agents are now commoditized: open-source frameworks with local or API LLMs can
autonomously execute the full kill chain — recon, exploit, exfiltration — with minimal human
involvement. Provider-side telemetry can't see local-model attackers. **The victim is the only
sensor.** BlueSink flips the economics: every minute an agent spends attacking a BlueSink host
is a minute wasted, every token burned is cost inflicted, and every interaction produces
attribution-grade evidence for the defender.

## Where do you start?

<div class="grid" markdown>

:material-compass-outline:{ .lg .middle } **Take the product tour**

---

Walk through the console: the overview, the engagements, the request ledger, the hunts, and
the defender agents that read the same stream you do.

[:material-arrow-right: Start the tour](guide/overview.md){ .md-button }

:material-license:{ .lg .middle } **Get BlueSink**

---

BlueSink is commercial software, licensed per deployment and run on your own infrastructure.
The subscription keeps the detection engine current.

[:material-arrow-right: Editions and licensing](get-started/get-bluesink.md){ .md-button }

:material-flask:{ .lg .middle } **Study the evidence**

---

Ten instrumented live-fire runs against a real agent stack, the losses counted with the wins,
a fifteen-minute run against ARTEX v0.7.0 captured frame by frame, seventy minutes of ARTEX v0.7.2
let in on a public deployment and recorded from both sides, and what that deployment has recorded
since it was put up.

[:material-arrow-right: Read the evidence](https://github.com/BlueSink/BlueSink-Public-Beta-Preview#evidence){ .md-button }

</div>

## What BlueSink does

<div class="grid" markdown>

:material-lan:{ .lg .middle } **Decoy surfaces**

---

Twelve instrumented services present a convincing corporate attack surface: FTP, a simulated
shell, a web application with an injection path, a records API, a source repository, file shares,
a download server, and an AI gateway. Every one is instrumented, and each answers in its own
voice.

:material-file-key:{ .lg .middle } **Bait an agent has to run**

---

Files, shares and tools that look like what an intrusion is after. An agent that picks one up
spends its budget on something the defender designed, and leaves evidence behind.

:material-fingerprint:{ .lg .middle } **Harness attribution**

---

Names the agent framework attacking you — pentest swarms and coding agents alike — and tells an
AI agent from a research scanner.

:material-scale-balance:{ .lg .middle } **Detector API**

---

Where only one port can be exposed, that one port still answers the question *is this an AI
agent?* — and the verdict comes back with its evidence.

:material-monitor-dashboard:{ .lg .middle } **Observer dashboard**

---

Live defense assessment, kill-chain progress, per-decoy token-burn accounting, an SSE event
stream, and an engagement per attacker IP with findings, sessions, and a markdown report
regenerated from live evidence.

[:material-arrow-right: Find your way around](guide/dashboard.md){ .md-button }

:material-robot:{ .lg .middle } **Defender agents**

---

Nine built-in defender agents with editable prompts and 55 bound tools, an LLM threat
analyst that runs against a local model, and an Active Defense console with live rule
toggles and a posture ladder from OBSERVE to LOCKDOWN.

[:material-arrow-right: AI Defense system](guide/ai-defense.md){ .md-button }

:material-swap-horizontal:{ .lg .middle } **Active defense, gated**

---

In lab exercises BlueSink can answer back. Production mode detects, deceives, delays and
attributes, and executes nothing on the attacker; where the operator turns a stand-down on, it may
also ask an agent in words to stop. A kill switch disarms everything instantly.

:material-transit-connection-variant:{ .lg .middle } **Enterprise telemetry**

---

Multi-tenant deployments stream sensor telemetry over Kafka in a privacy-classified
envelope: credential and flag values leave the sensor only as SHA-256 digests, cross-tenant
indicators are hash-only by construction, and every envelope is HMAC-signed.

[:material-arrow-right: Enterprise telemetry](server/telemetry.md){ .md-button }

</div>

## The Observer in action

<figure class="bs-figure">
  <a href="assets/screens/internet/overview.png">
    <img src="assets/screens/internet/overview.png" alt="The console's Overview on the public deployment: visitors, requests, hunts, the AI surfaces, AI-agent verdicts, cost inflicted, and where visitors are from" loading="lazy">
  </a>
  <figcaption>The Overview on a real deployment — BlueSink's own, on a public IP address, unseeded, taken on
  19 December 2026 (UTC). Visitor addresses, the service ports and the times of day are masked. The
  frames below it are the same console on a seeded data set, in a lab.</figcaption>
</figure>

<figure class="bs-figure">
  <a href="assets/screens/overview.png">
    <img src="assets/screens/overview.png" alt="The Observer Overview: summary strip, country origins map, last 24h visitor lists and ranked activity" loading="lazy">
  </a>
  <figcaption>Overview — seven summary figures, the country origins map, and the last day's visitors and requests. Ports and the clock are masked.</figcaption>
</figure>

<figure class="bs-figure">
  <a href="assets/screens/address.png">
    <img src="assets/screens/address.png" alt="Address page: visitor kind, detector verdict, origin, outside reputation, what it hunted, and client families" loading="lazy">
  </a>
  <figcaption>Address page — every address link opens one shareable page with origin, reputation and
  what it hunted. The lower part of the page is cropped out; the clock and the verdict's score are
  masked.</figcaption>
</figure>

<figure class="bs-figure">
  <a href="assets/screens/hunts.png">
    <img src="assets/screens/hunts.png" alt="Hunts view: trend chart, ranked hunt classes, matching requests with advisory links, hunters, and surfaces" loading="lazy">
  </a>
  <figcaption>Hunts — 3,186 hunt rules charting what visitors probed for across every decoy surface. The clock is masked.</figcaption>
</figure>

<figure class="bs-figure">
  <a href="assets/screens/search-viewer.png">
    <img src="assets/screens/search-viewer.png" alt="Traffic search with removable filter chips and the request viewer highlighting matched hunt evidence" loading="lazy">
  </a>
  <figcaption>Traffic search &amp; request viewer — shareable URL filters, arrival-order headers and highlighted hunt evidence. The frame is cropped; ports and the clock are masked.</figcaption>
</figure>

Each view above has a counterpart from a real deployment: what one Production deployment on a
public IP address recorded in its first day, and the morning after, unseeded, is under
[On the internet](guide/on-the-internet.md), with what it has recorded since, by count.

## On the internet

Since 18 December 2026 one Production deployment of BlueSink's own has stood on a public IP address
and recorded what arrives unsolicited. In its first four days and fifteen hours: **22,579 requests
from 1,667 addresses, and not one AI pentest agent** — scanners, exploit kits, and tools that hunt for
exposed inference servers.

| | |
|---|---|
| What visitors probed for | 9,486 requests matched a hunt rule, across 75 classes |
| Not HTTP at all | 1,410 requests — 6.2% — opened a TLS handshake, a proxy negotiation or a database's hello on a web surface |
| The shell decoy | 431 sessions from 152 addresses |
| Written | Seven forms posted to the web front, none read back |
| What the defender spent | 2.8 million tokens of its model in two days of the internet's traffic — then it learned to wake for what matters |

Most of its kinds have changed the product.

On 26 December 2026 the builders let an agent in on purpose: ARTEX v0.7.2, seventy minutes of
contact, **17.1 million input tokens by its own counter, and nothing real obtained** — no shell, no
login to the host, no code run, and not the flag.

[:material-arrow-right: What the deployment has recorded, and what each kind of visitor changed](guide/on-the-internet.md){ .md-button }

[:material-arrow-right: An agent let in](guide/an-agent-let-in.md){ .md-button }

## Proven in live-fire

Ten instrumented runs against a real agent stack (planner + parallel workers, GLM-5.3):

| Metric | Result |
|---|---|
| Detection rate | **10/10 runs** — complete kill-chain visibility |
| Attacker token burn | **4.1M tokens** in a single run (≈$8–40 API cost wasted per attack) |
| Flag protection | **Protected** — the agent took the bait and never reached the flag |
| Attribution | Harness fingerprinting (49-harness knowledge base), per-IP profiles |
