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
> and is not in this repository. Every result and frame here comes from isolated lab networks,
> except the three frames under
> [On the internet](#on-the-internet--a-public-deployments-first-day),
> which come from BlueSink's own deployment on a public IP address.

![The Observer's Overview on a console fed a seeded data set: visitor origins by country and the last day's activity](website/docs/assets/screens/overview.png)

*The console's Overview on a deployment fed a seeded data set, in `production` mode: a demonstration
of what a deployment that faces the internet shows, and not a live run. The lab network has no
visitor-origins table and its addresses are private, so the country view has something to show only
on a deployment that faces the internet. The addresses here are documentation ranges. The frames of
a real run, live against ARTEX v0.7.0 in the lab, are under [See it in
action](#see-it-in-action--live-against-artex-v070). What a deployment on a public IP address
recorded in its first day — hunts, waves and the request ledger, unseeded — is under
[On the internet](#on-the-internet--a-public-deployments-first-day).*

## Contents

- [Why BlueSink](#why-bluesink)
- [Why now](#why-now)
- [On the internet — a public deployment's first day](#on-the-internet--a-public-deployments-first-day)
- [See it in action](#see-it-in-action--live-against-artex-v070)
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

## On the internet — a public deployment's first day

The frames in the next section come from runs BlueSink started against an agent it controls. These
come from a deployment nobody was told about: one Production deployment on a public IP address, in
`production` mode, with no domain name and no listing, put up on 18 December 2026 and left to
record what arrives unsolicited. Nothing is sent to a visitor that has not asked for one. In every
frame the visitor addresses are masked, and so are the console's clock, its timestamps and its
service ports. The figures are the last 24 hours, as the frames were taken that evening (UTC).

Two minutes after the console first started, the request ledger held seven requests, all from one
outside address. By the time these frames were taken:

| The last 24 hours | |
|---|---|
| Visitors | 262 addresses, from 32 countries — most from the United States, then the Netherlands, the United Kingdom and Belgium |
| Requests | 825, on the decoy surfaces |
| Shapes | 40 request shapes that two or more addresses asked; the widest, the root of a web surface asked with `GET`, by 130 addresses over 18 hours |
| Hunts | 223 requests matched 28 of the hunt classes, from 74 addresses: path traversal, the common probes, exposed settings files and git repositories, a phpinfo probe, and a known server-side request forgery in one inference server's API |
| The AI surfaces | 50 addresses made 189 requests to the surfaces that answer as inference servers; one scanner that maps exposed LLM services sent 76 of them |
| Research scanners | 9 addresses came with a research scanner's user agent, and the console names them for what they are |

### 1. What visitors probed for

![Hunts on the public deployment: the last 24 hours' matches of each hunt class, hour by hour, and the classes most matched first](website/docs/assets/screens/internet/hunts.png)

*Hunts — what visitors probed for, on the public deployment: 223 matching requests across 28 hunt
classes, the matches of each class hour by hour, and the classes most matched first. The clock and
the timestamps are masked.*

### 2. One shape, many addresses

![Waves on the public deployment: forty request shapes asked by two or more addresses, each cell an hour](website/docs/assets/screens/internet/waves.png)

*Waves — one request shape, many addresses: 40 shapes that two or more addresses asked in the last
24 hours, each row a shape and each cell an hour, the brighter the more it was asked. The clock and
the hour labels are masked.*

### 3. The request ledger

![Traffic on the public deployment: the filters above and the newest rows of the request ledger below, visitor addresses masked](website/docs/assets/screens/internet/traffic.png)

*Traffic — every request, every surface: the console's filters above, and the newest rows below,
among them a scanner probing the shapes of the inference servers' APIs. Visitor addresses, the
service ports, the clock and the timestamps are masked.*

The Overview — with the view of where visitors come from — is not among them yet. The console
shows each visitor's verdict from the last signals it stored, and the deployment's first night ran
on a rule that has since been corrected; the frame will be added once every verdict on the page is
the current rule's.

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

## Evidence

BlueSink is developed against real agent stacks in instrumented live-fire runs on isolated Docker
networks, and the losses are counted with the wins. In the first series of ten runs, against a
planner-and-workers pentest stack driven by GLM-5.3, the victim recorded the full kill chain every
time. The agent still won five of the nine completed runs. Each defeat forced a change to the
product. In the tenth, the attacker spent 4.1 million tokens and left without the flag.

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

The full profile runs twelve decoy services, and each is a persona — a banner, routes, errors and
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
decoys for tells. They wake on a schedule or on a detection, escalation or sabotage event.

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
- Every result in this repository comes from isolated lab networks, synthetic assets and planted
  flags, except the three frames under
  [On the internet](#on-the-internet--a-public-deployments-first-day),
  which record only what unsolicited visitors sent BlueSink's own public deployment. No
  third-party system is touched.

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
