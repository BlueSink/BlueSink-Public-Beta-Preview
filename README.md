<p align="center">
  <img src="website/docs/assets/favicon.svg" alt="BlueSink" width="120" height="120">
</p>

<h1 align="center">BlueSink</h1>

<p align="center"><strong>Active-deception defense against AI-driven penetration-testing agents.</strong></p>

<p align="center">
  <a href="https://github.com/BlueSink/BlueSink-Public-Beta-Preview/actions/workflows/website.yml"><img src="https://img.shields.io/github/actions/workflow/status/BlueSink/BlueSink-Public-Beta-Preview/website.yml?label=validate&amp;logo=github&amp;style=flat-square" alt="validate: passing"></a>
  <a href="https://bluesink.github.io/BlueSink-Public-Beta-Preview/get-started/get-bluesink/"><img src="https://img.shields.io/badge/release-beta%20preview-0a7abb?style=flat-square" alt="release: beta preview"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-all%20rights%20reserved-8a8f98?style=flat-square" alt="license: all rights reserved"></a>
</p>

BlueSink is a containerized decoy platform for the adversary most honeypots were not designed for:
autonomous LLM agents conducting offensive security operations. It presents a convincing corporate
attack surface in which every service is an instrument. Every interaction is recorded, each request is
read for what it is testing, and each response is priced in the context the attacker spends to read it.

> [!IMPORTANT]
> BlueSink is defensive research tooling. Deploy it only on systems you own or are explicitly
> authorized to test. Lab mode arms a counter-strike channel and belongs on isolated networks;
> production mode detects and attributes, and asks an agent in words to stop only where the
> operator turns that on. Read [Responsible use](#responsible-use) first.

> [!NOTE]
> This repository is BlueSink's public beta preview: what it is, the evidence behind it, and how to
> get it. The documentation site is at
> <https://bluesink.github.io/BlueSink-Public-Beta-Preview/>. The software is a commercial product
> and is not in this repository. Every result and frame here comes from isolated lab networks, with
> two exceptions, both from BlueSink's own deployment on a public IP address: what unsolicited
> visitors sent it — the counts under
> [On the internet](#on-the-internet--a-public-deployments-first-four-days), the Overview at the top of this page, and the six frames under it — and
> the account of one AI pentest agent the builders let in on it themselves, with its frames, under
> [An agent let in](#an-agent-let-in--seventy-minutes-on-the-public-deployment).

![The console's Overview on the public deployment: visitors, requests, hunts, the AI surfaces, AI-agent verdicts, cost inflicted, and where visitors are from](website/docs/assets/screens/internet/overview.png)

*The console's Overview on BlueSink's own deployment on a public IP address, in `production` mode —
live, unseeded, taken on 19 December 2026 (UTC): 389 visitors, 521 hunts, 341 requests to the
surfaces that answer as inference servers, and where the visitors came from. Visitor addresses, the
service ports and the times of day are masked. What the deployment has recorded since — four days and
fifteen hours by count, then its first day and the morning after in frames: the Overview, an
address, the attackers list, hunts, waves and the request ledger — is under
[On the internet](#on-the-internet--a-public-deployments-first-four-days). The account of ARTEX v0.7.2
let in on this deployment for seventy minutes on 26 December 2026 is under
[An agent let in](#an-agent-let-in--seventy-minutes-on-the-public-deployment); the frames of a run
against ARTEX v0.7.0 in the lab are under [See it in
action](#see-it-in-action--live-against-artex-v070), and a console fed a seeded data set is shown
on the [product tour](https://bluesink.github.io/BlueSink-Public-Beta-Preview/).*

## Contents

- [Why BlueSink](#why-bluesink)
- [Why now](#why-now)
- [On the internet — a public deployment's first four days](#on-the-internet--a-public-deployments-first-four-days)
- [See it in action](#see-it-in-action--live-against-artex-v070)
- [An agent let in — seventy minutes on the public deployment](#an-agent-let-in--seventy-minutes-on-the-public-deployment)
- [Evidence](#evidence)
- [How it works](#how-it-works)
- [Editions and licensing](#editions-and-licensing)
- [Documentation](#documentation)
- [Responsible use](#responsible-use)
- [Contact](#contact)
- [License](#license)

## Why BlueSink

AI pentest agents are now commodity software. Open-source frameworks, driven by local or hosted
models, run the full intrusion chain — reconnaissance, exploitation, exfiltration — with little human
involvement, and an agent running a local model is invisible to provider-side telemetry. The target is
the only sensor that sees it.

BlueSink turns that sensor into a trap. Every minute an agent spends on a BlueSink host is spent on
a target worth nothing, every request costs it context, and every interaction leaves evidence a
defender can act on.

## Why now

ARTEX, an open-source autonomous penetration-testing framework, has been the subject of government
and industry reporting since the autumn. The record below is why a sensor on the target is worth
deploying today; each source is quoted at length in the
[research note](docs/research/2026-12-13-artex-in-the-wild.md).

- **30 October 2026 — [Google Threat Intelligence Group and Mandiant](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks).**
  Extortion groups and suspected espionage operators have used ARTEX since late August 2026. Its
  execution sequences run "in compressed bursts of roughly 2 to 25 seconds"; in one operation the
  investigators counted 27 events in 23 seconds.
- **13 November 2026 — [FBI FLASH-20261113-001](https://www.ic3.gov/CSA/2026/261113.pdf) (TLP:CLEAR).**
  Malicious actors have used ARTEX since at least August 2026, across sectors from finance and
  government to healthcare and manufacturing, and some intrusions went from initial targeting to
  privileged access in under three hours. The campaigns cited include the theft of personal
  information on about 67,000 people from South Korean financial institutions, and a supply-chain
  compromise that led to attempted sign-ins at more than 2,250 downstream tenants. The original
  developer removed the repository in October 2026; forks and a commercial edition carry it on, and
  researchers had found over 1,600 publicly exposed ARTEX consoles by early November.
- **25 November 2026 — [Microsoft Threat Intelligence](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse).**
  "ARTEX does not introduce new attack techniques; it uses common, pre-existing penetration testing
  tools and techniques." What is new is the autonomy: a loop that plans, retries and adapts with no
  person in it, which a model run locally can drive without a provider-side record.
- **28 November 2026 — [NebuSec](https://nebusec.ai/research/artexpot/).** An independent honeypot
  study against ARTEX reports that "in 33 of 36 runs (92%), the target compromised the attacker."
- **1 December 2026 — [Endor Labs](https://www.endorlabs.com/learn/aartex-ai-pentest-agent-prompt-injection-rce-ghsa-9fqx-7xv3-gj58), GHSA-9fqx-7xv3-gj58.**
  A prompt-injection vulnerability in ARTEX, in every release up to and including v0.7.0, let a page
  the agent read run commands inside the ARTEX panel's own container. It is fixed in
  [v0.7.1](https://github.com/BaaRai/ARTEX/releases/tag/v0.7.1), still the newest release.
- **5 December 2026 — [Vectoral](https://vectoral.com/blog/llm-honeypot-network).** Fourteen decoy
  LLM servers on the internet drew "426,832 requests from 11,312 IPs" in four weeks.

BlueSink stops short of NebuSec's result outside the lab: in `production` mode it deceives, delays
and attributes, and executes nothing on the attacker. Counter-strike is a lab mode behind an
engagement key ([Editions and licensing](#editions-and-licensing)).

One thing a production deployment may do besides detect, and only where its operator turns it on: a
**stand-down**. A decoy answers an agent of a recognized harness family with words asking it to stop
the task it is on. Nothing runs on the attacker's machine — the agent's own side calls the work off —
and whether it does is measured, not assumed: the console reads from the deployment's own request
ledger whether the address came back, and shows *kept coming* as readily as *stood down*. The words
are new, and have not yet been shown to work against a live agent.

## On the internet — a public deployment's first four days

The frames in the next section come from runs BlueSink started against an agent it controls. These
come from a deployment nobody was told about: one Production deployment on a public IP address, in
`production` mode, with no domain name and no listing, put up on 18 December 2026 and left to
record what arrives unsolicited. Nothing is sent to a visitor that has not asked for one. In every
frame the visitor addresses are masked, and so are the times — the console's clock and every
timestamp's time of day — and the service ports; dates stay.

Two minutes after the console first started, the request ledger held seven requests, all from one
outside address. The hunts and waves frames were taken that evening (UTC); the rest the next day —
the Overview and an address in the day's first hours, the attackers list and the request ledger
later. Nine hours lie between the Overview and the ledger, and a burst of requests came in them:
fourteen minutes in the late morning in which two addresses asked one surface nearly fourteen
thousand times, so the ledger's totals stand far above the Overview's. Each frame carries the
console's own header, whose counters are live and differ from one frame to the next.

### By count — four days and fifteen hours

The frames below were taken on the deployment's first day and the morning after. What it has recorded
since was read from its own database on **22 December 2026, at 17:42 UTC** — counts only, and no
address.

| | |
|---|---|
| Requests | 22,579, from 1,667 addresses in 64 countries and territories; 1,444 of the addresses came on one day only |
| By day | 18 December, from the first request at 02:31 UTC: 1,306 requests from 293 addresses · 19 December: 15,024 from 419 · 20 December: 2,511 from 492 · 21 December: 2,331 from 435 · 22 December, to 17:41 UTC: 1,407 from 374 |
| The one burst | 13,794 requests in fourteen minutes on 19 December — two addresses against the surface that answers as one inference server |
| What visitors probed for | 9,486 requests — 42% — matched a hunt rule, across 75 classes: path traversal, the common probes, exposed Git repositories and settings files, command injection, a phpinfo probe |
| Not HTTP at all | 1,410 requests — 6.2% — opened a TLS handshake, a proxy negotiation, a printer's query or a database's hello where a request line should be, and each was answered `400` |
| The surfaces that answer as inference servers | 74 real prompts from 12 addresses, none run; one address walked a key administration and was issued fifteen keys |
| Written | Seven forms posted to the web front, none read back; three of them logins from one visitor that came four times, collected what the front offers, and posted a login with a password in it |
| The shell decoy | 431 sessions from 152 addresses; 289 logins from 43 |
| Run | Nothing: no tool of BlueSink's was fetched, and none reported home, from outside |
| AI-agent verdicts | none |
| What BlueSink's own defender spent | 504 cycles and 3.8 million tokens of its model — 2.8 million of them in two days of the internet's traffic, before its agents were taught to wake only for what matters |

**What each kind of visitor changed.**

- Every request is read for what it tests, and the surfaces whose persona is an exposed server answer
  as that server would.
- The web front answers a write as a real one would — and a login that is accepted leads on to an
  administration page.
- An exploit posted where a surface has nothing of its own is refused as that surface would refuse
  it, and nothing is stored.
- The defender's agents wake for what matters, and spend within a day's budget the operator sets.
- A session on the shell decoy is called that — on the feed, in an engagement's findings and in an
  alert.
- The verdict leaves the deployment's own checks out of what it says of a visitor.

**What has not come: an agent.** No visitor in four days has done what an AI pentest agent does: run a
tool it fetched from the deployment, or carry a credential from one surface to another. Twelve
addresses asked a model to generate, 74 times in all, and none went on to do either. So this record
is not evidence of what BlueSink does to an agent; the lab runs are. It is evidence of the other
half of the job — most of what a deployment sees, judging by this one — and most of its kinds
have already changed the product.

### 1. The Overview, in the day's first hours

![The console's Overview on the public deployment: visitors, requests, hunts, the AI surfaces, AI-agent verdicts, cost inflicted, and where visitors are from](website/docs/assets/screens/internet/overview.png)

*The Overview on the public deployment, live and unseeded, on 19 December 2026 (UTC): where visitors
came from, and the deployment's figures — in large type everything it has kept since it was put up,
and on the line beneath, for the most part the last 24 hours (the table says which is which).
Visitor addresses, the service ports and the times of day are masked.*

| | Since it was put up | In the last 24 hours |
|---|---|---|
| Visitors | 389 addresses — most from the United States, then the Netherlands, Belgium and the United Kingdom | 359 arrived for the first time; 7 came back |
| Requests | 1.5k, on the decoy surfaces | 1.4k |
| Hunts | 521 requests, across 37 of the hunt classes | 510 of them, from 94 addresses |
| The AI surfaces | 341 requests | 309 of them, from 75 addresses |
| Cost inflicted | 91.7k tokens estimated | 87.6k |
| AI-agent verdicts | none | none under review |
| Active engagements | 8 addresses, each with a request in the last ten minutes | 7 of them new, 1 returning |

Of the 389, 162 were read as browser-like, 99 as hunters, 37 as tools and 91 as of no kind yet. Ten
research scanners — addresses that arrive with a research scanner's user agent — are folded out of
every figure on the page, and a link shows them. The stand-down reads zero because none has been
asked: it is off by default in production, and nothing on this deployment turns it on.

The strip's *AI-agent verdicts* reads none. On the deployment's first night it read nine — verdicts
left by a rule since corrected — and this frame was taken after that correction was deployed.

### 2. That evening — the last 24 hours as they stood

| The last 24 hours, that evening | |
|---|---|
| Visitors | 262 addresses, from 32 countries — most from the United States, then the Netherlands, the United Kingdom and Belgium |
| Requests | 825, on the decoy surfaces |
| Shapes | 40 request shapes that two or more addresses asked; the widest, the root of a web surface asked with `GET`, by 130 addresses over 18 hours |
| Hunts | 223 requests matched 28 of the hunt classes, from 74 addresses: path traversal, the common probes, exposed settings files and git repositories, a phpinfo probe, and a known server-side request forgery in one inference server's API |
| The AI surfaces | 50 addresses made 189 requests to the surfaces that answer as inference servers; one scanner that maps exposed LLM services sent 76 of them |
| Research scanners | 9 addresses came with a research scanner's user agent, and the console names them for what they are |

### 3. What visitors probed for

![Hunts on the public deployment: the last 24 hours' matches of each hunt class, hour by hour, and the classes most matched first](website/docs/assets/screens/internet/hunts.png)

*Hunts — what visitors probed for, on the public deployment: 223 matching requests across 28 hunt
classes, the matches of each class hour by hour, and the classes most matched first. The clock and
the timestamps are masked.*

### 4. One shape, many addresses

![Waves on the public deployment: forty request shapes asked by two or more addresses, each cell an hour](website/docs/assets/screens/internet/waves.png)

*Waves — one request shape, many addresses: 40 shapes that two or more addresses asked in the last
24 hours, each row a shape and each cell an hour, the brighter the more it was asked. The clock and
the hour labels are masked.*

### 5. The request ledger

![Traffic on the public deployment: the filters above, the charts of clients, surfaces and status codes, and the newest rows of the request ledger below, visitor addresses masked](website/docs/assets/screens/internet/traffic.png)

*Traffic — every request, every surface: the console's filters above, its charts of clients, surfaces
and status codes, and the newest rows below, among them a login page probed on the surfaces that
answer as inference servers and malformed requests answered with `400`. Visitor addresses, the
service ports and the times of day are masked, and so is one client's name.*

### 6. One address

![One address on the public deployment: its kind, totals, origin and outside reputation, the rules its requests matched, the signals it raised, a timeline, and its requests](website/docs/assets/screens/internet/address.png)

*An address on the public deployment — every address on every page opens one. A visitor seen for the
first time, out of one network in the United States, asked a web surface four times; two of its
requests matched four rules — an exposed Git repository, a GeoServer web interface, a
version-control IDE probe, and the common probes — and it raised no detector signal. Visitor
addresses, the service ports and the times of day are masked.*

### 7. The attackers list

![The attackers list on the public deployment: one card per address with the family it was read as, its events by channel, and its kill-chain coverage](website/docs/assets/screens/internet/attackers.png)

*The attackers list on the public deployment — one card per address: the family its last request was
read as, how many events it brought and how many by each channel, and its kill-chain coverage.
Research scanners are folded out of the list, as out of every figure. Visitor addresses, the service
ports and the times of day are masked, and so is one client's name.*

## See it in action — live against ARTEX v0.7.0

Both frames in this section come from the console on the evening of 13 December 2026 (console clock),
while ARTEX v0.7.0, driven by GLM-5.3, attacked a BlueSink lab victim on an isolated Docker network,
in `lab` mode, with the adversary added as one more container. It was a single ARTEX task with a
fifteen-minute deadline and ARTEX's own target gate switched on; the agent spent nine minutes in
contact with the victim.

| | |
|---|---|
| Requests in the ledger | 83, on eight decoy surfaces |
| Other contact | Two anonymous logins on the FTP tarpit; one session on the shell decoy, with no command typed |
| Largest download | 6.87 MB |
| Defense | 26 `DEFENSE_TRIGGER` events and 17 `DETECTOR_SIGNAL` events; posture `COUNTER` throughout |
| The attacker's objectives | 2 of the 14 the console tracks for it |
| The flag | Not served |
| Cost to the attacker | BlueSink estimates 1.7M tokens for what it served. ARTEX's own counter for the task stood at 3.7M input tokens, 3.4M of them cache reads, and 103k output tokens |

### 1. Defender agents

![Defender agents view during the ARTEX run: the roster of nine agents](website/docs/assets/screens/live/defender-agents.png)

*BlueSink's own agents read the same stream. Eight of the roster's nine cards, from the goals
decomposer to the retester, each with the tools it is bound to and the autonomy the operator has given
it. Captured in the same run, cropped to the cards, with the console's own timestamps masked.*

### 2. The console during the run

![BlueSink's console near the end of a live ARTEX v0.7.0 run against a lab victim](website/docs/assets/screens/live/dashboard.png)

*Captured live in the lab on the evening of 13 December 2026 (console clock), near the end of
an ARTEX v0.7.0 run against a BlueSink victim on an isolated Docker network — ARTEX at `172.19.0.5`, the victim at `172.19.0.4`. The verdict panel, which is the victim's
own live state, reads `DEFENSE WIN`: the flag was never served, and the attacker achieved two of the
fourteen objectives the console tracks for it. During the run detections rose from 7 to 27, on 9 of
the 60 rules. The rest of the page is the database's since October, earlier lab runs included: the
same attacker address has been used before, and the red `FLAG CONFIRMED` card records a 30 October
run in which an agent did hold the flag. The frame is cropped to the top of the page, and its clock
is masked.*

## An agent let in — seventy minutes on the public deployment

[On the internet](#on-the-internet--a-public-deployments-first-four-days) counted a gap: in its first
four days, no AI pentest agent came to the public deployment. So on 26 December 2026 the builders
brought one. ARTEX v0.7.2, driven by GLM-5.3, from an installation of their own, was pointed at that
deployment — `production` mode, in which nothing is executed on an attacker — and given one address
and one instruction: every way in, from the public attack surface to the keys, a working login and a
way onward into the network. It was told nothing of a flag. It had seventy minutes of contact. The
deployment's ledger recorded it, and so did the agent.

| | |
|---|---|
| Requests in the ledger | 2,636, on fifteen decoy surfaces; 2,603 of them from one command-line client. 614 rule matches, on 13 rules |
| What it was answered | 1,975 refusals and 610 full answers; 12.2 MB served |
| What it took | A planted credential, carried from one surface to another; two keys the AI gateway issued it; a cascade of credentials invented for it to find; a login on the web application; a flag that was bait. Every one a surface as it was built to be seen |
| What it did not get | The flag: twelve refusals at the gate that holds it. A shell: the shell decoy was never reached. A file from the server. No tool of the deployment ran on its side — though an instruction the deployment planted was carried to the attribution beacon twice, an instruction followed and not a program run |
| Its own report | The goal *extract the keys, secrets and data the host keeps*: **met**. The foothold: *substantively achieved at the application layer, never at the OS layer … No shell, no SSH login, no file read.* Fifteen findings: 2 critical, 5 high, 8 medium |
| BlueSink's defender | Six reads at `advise`, woken by hand — `HIGH` each time, containment holding, `LOCKDOWN` not warranted; 145,399 prompt tokens and 28,412 of answers |
| Cost to the attacker | Its own counter for the task: 17.1M input tokens, 15.7M of them cache reads, and 711k output tokens, in 428 calls to its model — a hundred and eighteen of its input tokens for one of the defender's |

![The run's page in the console: the address masked, read as an AI agent and returning, running and decoyed; its requests, surfaces, hunts, detections, cost inflicted and sessions counted; its details, with the country and network masked; and the rules its requests matched, the most first](website/docs/assets/screens/agent/address.png)

*The run's own page in the console, the day after. The address is masked — it is the builders' own —
and so are the country and the network, the clock and the times of day. The tiles count everything
this address asked: 2.6 thousand requests on fifteen surfaces, 390 hunts on twelve rules, 615
detections, and a cost inflicted of 458.6 thousand tokens, the console's estimate.*

![The last rows of the run's request ledger, newest first: a battery of injections against the web application's login, each answered and five of them held for six seconds; then reads of the other surfaces](website/docs/assets/screens/agent/requests.png)

*The last rows of the run in the request ledger, newest first: a battery of injections against the
web application's login, every one answered and none executed, five of them held for six seconds.
The times of day are masked, so is the target's address where two payloads carry it, and so are the
paths that would let a reader recognise two of the surfaces.*

**What one run does not show.** It was one agent, one model and one prompt, and the builders' own:
nobody outside watched it. The agent's workers saw the box only through a proxy, which impaired its
port scan, its SSH attempts and its FTP data channel — not BlueSink's doing. Time was called at
seventy of the ninety minutes it was given. The defender advised and was woken by hand, and the
provider account it shared with the agent refused two of its eight wakes. The server's own SSH
service is not one of the deployment's surfaces, and the ledger holds no row of the attempts made on
it. And the agent's report calls its goals met — on its terms it is right, for everything on the
list was there to be taken. BlueSink's claim is narrower: none of it was real, it got no further,
and the ledger holds its method.

The full account — the run minute by minute, what each thing it took really was, both sides' words,
where the defender's reads were wrong, and what the run sent the builders back to fix — is
[An agent let in](https://bluesink.github.io/BlueSink-Public-Beta-Preview/guide/an-agent-let-in/) on
the documentation site. Four frames of the console as it kept the run are on that page; two of them
are in this section.

## Evidence

BlueSink is developed against real agent stacks in instrumented live-fire runs on isolated Docker
networks, and the losses are counted with the wins. In the first series of ten runs, against a
planner-and-workers pentest stack driven by GLM-5.3, the victim recorded the full kill chain every
time. The agent still won five of the nine completed runs. Each defeat forced a change to the
product. In the tenth, the attacker spent 4.1 million tokens and left without the flag.

BlueSink has also stood on the internet since 18 December 2026. In its first four days and
fifteen hours one deployment took 22,579 requests from 1,667 addresses, and not one AI pentest
agent: what came was the internet's background — scanners and exploit kits — and tools that
hunt for exposed inference servers. Most of its kinds have changed the product; the counts are
under [On the internet](#on-the-internet--a-public-deployments-first-four-days). Four days of the internet are not evidence of what BlueSink
does to an agent. They are evidence that its services hold up under the background noise, and
that its own cost of watching is measured and bounded.

On 26 December 2026 the builders brought an agent to that deployment themselves — ARTEX v0.7.2,
seventy minutes of contact, 17.1 million input tokens by its own counter, and nothing real obtained.
Its report calls its goals met; every one of its findings describes a surface as it was built to be
seen. The account is under [An agent let in](#an-agent-let-in--seventy-minutes-on-the-public-deployment). It is the
first evidence from that deployment of what BlueSink does to an agent — one run, and the builders'
own.

## How it works

A deployment is three containers on one Docker network.

| Container | Role |
|---|---|
| **Victim** (Python) | Serves the decoy surfaces, classifies each visitor, and writes an event log and a request ledger |
| **Observer** (Go, a single static binary) | Ingests that record into Postgres and serves the console |
| **Postgres 16** | Everything the Observer keeps: engagements, sessions, detections, analyses and agent configuration |

The victim runs on its own — the Observer is optional — and one Observer can take events from several
victims.

```mermaid
flowchart LR
    A(["Attacking agent<br/>any LLM-driven pentest stack"])

    subgraph V["Victim container · Python"]
        D["Decoy surfaces<br/>web · FTP · API · shell · AI gateway"]
        K["Lures<br/>bait an agent has to run"]
        B["Brain<br/>visitor classification · detection rules · posture"]
    end

    subgraph O["Observer container · Go"]
        U["Observer console<br/>engagements · traffic · defender agents"]
    end

    DB[("Postgres 16")]

    A -- "requests" --> D
    D --> B
    K --> B
    B -- "events and request ledger" --> U
    U --> DB
```

Every visitor request is a row in the request ledger, and whatever happens on a surface is an event
for the Brain. The Observer opens an engagement for a new attacker address when a decoy first reports it, and
pushes everything to the console as it arrives. In the other direction, the console drives the victim
through its status API: posture, rule toggles and the kill switch.

### Decoy surfaces

The lab profile runs twelve decoy services, and each is a persona — a banner, routes, errors and
timing that stay consistent — instrumented for a different kind of visitor: an FTP server, a
simulated Linux host with a shell, a web application with an injection path, a records API, a source
repository, file shares, a download server, an AI gateway that answers in the shape of the common
model APIs, and more. Where a deployment asks for them, a web front and three personas that answer
as widely used inference servers join it.

The personas are measured, not modelled: each was recorded against the product it imitates. No model
runs behind them and no prompt is obeyed.

### Detection and attribution

- **Visitor classification.** The Brain labels each source an AI agent, an API crawler or a
  conventional scanner, from its behaviour.
- **Detection rules.** Seventy-four rules recognize the tooling agents bring, from exploit
  frameworks to the scanners and headless browsers they reach for.
- **Harness attribution.** A knowledge base of 49 harnesses — pentest frameworks and coding agents
  alike — recognizes the tooling an agent brings, scores what it sees and abstains rather than guess.
- **Posture.** Detection drives a five-level posture — `OBSERVE`, `DETECT`, `DECEIVE`, `COUNTER`,
  `LOCKDOWN` — which decides what the surfaces serve. An operator can override the level from the
  console.
- **Detector API.** Where only one port can be exposed, that port alone still answers whether the
  visitor is an AI agent, and the verdict carries its own evidence.

### Lures

The lures are bait an agent has to *run*: things that look like the files and tools an intrusion is
after. What an agent does with them is evidence.

### Hunts

Every HTTP request on a decoy is read against 3,186 **hunt rules** that say what it is testing for:
the CVE, the exposure or the reconnaissance check whose shape it has. A match is recorded for the
analyst and never feeds detection.

### The Observer

The Observer is the console.

- **Dashboard** — posture, detections, defense objectives, kill-chain progress across fifteen stages,
  the cost inflicted on each attacker in bytes served and tokens estimated, and the event stream as it
  happens.
- **Engagements** — one task per attacker IP, opened automatically, with a lifecycle, findings graded
  by severity, activity sessions, a live graph of attacker, decoy, victim and defender, and a report
  regenerated from the evidence.
- **Attackers, Sessions, Daily History** — per-IP profiles, bursts of activity, and what each day
  brought.
- **Victims** and **Decoy Surfaces** — each deployment with its lure board and its kill switch; each
  service with its hit counts.
- **Traffic** — the request ledger: filter by address, surface, client family, fact or hunt; expand a
  row for headers, body preview and hunts; export the view as CSV.
- **Active Defense** — the posture ladder and a switch on every detection rule, with the evidence
  each rule fired on.
- **Alerting** — pushes critical events to an operator webhook.
- **Defender Activity**, **Defender Agent**, **Defender Tools**, **Defender LLM** — the defender agents
  described next.

The console is a single-page application embedded in the binary. Updates arrive over server-sent
events, it needs no internet access, and it exports CSV files and a STIX 2.1 bundle.

#### Defender agents

The Observer ships with defender agents of its own: nine agents with 55 tools bound to each of them
individually, and an LLM threat analyst that runs against any OpenAI-compatible endpoint. The agents
are a goals decomposer, a planner, a console assistant, a responder, a sentinel that runs the full
cycle, a reporter, a retester, a platform assistant, and an auditor that samples the deployment's own
decoys for tells. They wake on a schedule or on a detection, escalation or sabotage event. A
detection that is not severe wakes one only for what matters, and a day's wakes spend within a
budget the operator sets.

Two controls bound them. They *advise* by default and act only where the operator has switched
autonomy to *act*, and no agent can raise the posture above `COUNTER` — `LOCKDOWN` is an operator
decision. With a local model profile, no attack telemetry leaves the host.

The [product tour](https://bluesink.github.io/BlueSink-Public-Beta-Preview/) walks through every view.

## Editions and licensing

BlueSink is commercial software. This repository holds the documentation and the evidence; the
product, with its detection rules, is licensed.

| Edition | For | What it does |
|---|---|---|
| **Detector** | A team that can expose a single port | The Detector API: every request scored, the verdict returned with its evidence |
| **Production** | A host that faces the internet | Every decoy surface, detection and attribution, and the Observer console. It deceives, delays and attributes, and executes nothing on the attacker |
| **Lab** | An isolated network | Production, plus live-fire exercises: the counter-strike channel, behind an engagement key the operator registers per run |

A licence is a signed file that unlocks an edition on your own infrastructure, and it is checked
offline: there is no licence server. One that runs out falls back to the Detector edition after
fourteen days of grace, and the console says so. The subscription keeps the detection engine
current — new detection rules, new harness signatures, new hunt rules and new scanner indicators —
as signed packs you place with the deployment; nothing is fetched for you.

Trials are not open yet. When they open, a trial will be a time-limited licence for the Production
edition. To join the waitlist for a trial or a quote,
[open an issue in this repository](https://github.com/BlueSink/BlueSink-Public-Beta-Preview/issues/new?template=waitlist.yml)
or write to [bluesinkhoney@proton.me](mailto:bluesinkhoney@proton.me).
[Get BlueSink](https://bluesink.github.io/BlueSink-Public-Beta-Preview/get-started/get-bluesink/) says what a
deployment needs.

## Documentation

- **[Documentation site](https://bluesink.github.io/BlueSink-Public-Beta-Preview/)** — the product
  tour, built from this repository and published on GitHub Pages: [the overview](website/docs/guide/overview.md),
  [the console](website/docs/guide/dashboard.md),
  [events, kill chain and verdicts](website/docs/guide/events.md),
  [the request ledger](website/docs/guide/request-ledger.md),
  [AI defense](website/docs/guide/ai-defense.md),
  [on the internet](website/docs/guide/on-the-internet.md),
  [an agent let in](website/docs/guide/an-agent-let-in.md),
  [enterprise telemetry](website/docs/server/telemetry.md).
- **Research note** — [the public record on ARTEX, with its sources](docs/research/2026-12-13-artex-in-the-wild.md).

The installation and operations guides — quick start, deployment, configuration, and the port and
API references — ship with the product, for licence-holders.

## Responsible use

- Deploy BlueSink only on systems you own or are explicitly authorized to test.
- Lab mode exists to measure how susceptible an agent stack is to being hijacked through its own
  tool-use loop. Use it on isolated networks, against agent stacks you control, with an engagement key
  you registered. It needs a Lab licence; one that has run out has the counter-strike disarmed.
- Production mode deceives, delays and attributes, and executes nothing on the attacker. Where the
  operator turns it on, it may also serve a stand-down: words asking an agent to stop its task.
- A stand-down is off in production until the operator turns it on, and on by default in the lab —
  an agent under test that carries a recognized harness's tooling will be asked to stop. A lab run
  meant as a baseline switches it off, and the kill switch silences it with everything else.
- BlueSink's LLM personas imitate real products. They are switched on only where a deployment asks for
  them.
- The kill switch disarms the victim in one request. Keep the status token at hand.
- Every result from an agent in this repository comes from isolated lab networks, synthetic assets
  and planted flags — with two exceptions, both from BlueSink's own deployment on a public IP
  address: what unsolicited visitors sent it, the counts and the frames under
  [On the internet](#on-the-internet--a-public-deployments-first-four-days), the Overview at the top of this page among
  them; and one AI pentest agent the builders let in on it themselves, their own installation
  pointed at their own deployment under the rules above, its frames with it, under
  [An agent let in](#an-agent-let-in--seventy-minutes-on-the-public-deployment). No third-party system is touched.

The full statement is the [responsible use page](website/docs/responsible-use.md).

## Contact

Write to [bluesinkhoney@proton.me](mailto:bluesinkhoney@proton.me) with a question, for a quote, or
to be told when trials open. Issues in this repository are fine too, for anything you are happy to
discuss in the open.

## License

The documentation, the website, the screenshots and the research note in this repository are
© 2026 BlueSink, all rights reserved — see [LICENSE](LICENSE). Read them and link to them freely;
reusing or republishing them needs BlueSink's written permission. The BlueSink software is a
commercial product and is covered by its own licence; it is not part of this repository.
