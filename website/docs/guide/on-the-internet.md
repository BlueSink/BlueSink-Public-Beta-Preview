# On the internet

The other frames on this site come from a console fed a seeded data set, or from live-fire runs in
an isolated lab. These come from a deployment nobody was told about: one Production deployment on a
public IP address, in `production` mode, with no domain name and no listing, put up on 18 December
2026 and left to record what arrives unsolicited. Nothing is sent to a visitor that has not asked
for one. The counts further down were read from the same deployment's own database on 22 December
2026.

In every frame the visitor addresses are masked, and so are the times — the console's clock and
every timestamp's time of day — and the service ports; dates stay.

Two minutes after the console first started, the request ledger held seven requests, all from one
outside address. The hunts and waves frames were taken that evening (UTC); the rest the next day —
the Overview and an address in the day's first hours, the attackers list and the request ledger
later. Nine hours lie between the Overview and the ledger, and a burst of requests came in them:
fourteen minutes in the late morning in which two addresses asked one surface nearly fourteen
thousand times, so the ledger's totals stand far above the Overview's. Each frame carries the
console's own header, whose counters are live and differ from one frame to the next.

## By count — four days and fifteen hours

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

**Then one came, because we let it in.** On 26 December 2026 ARTEX v0.7.2 was pointed at this
deployment for seventy minutes, by BlueSink's builders, and both sides kept a record: what it took,
what it spent and what it did not get. The account is [An agent let in](an-agent-let-in.md).

## The Overview — in the day's first hours

<figure class="bs-figure">
  <a href="../../assets/screens/internet/overview.png">
    <img src="../../assets/screens/internet/overview.png" alt="The console's Overview on the public deployment: visitors, requests, hunts, the AI surfaces, AI-agent verdicts, cost inflicted, and where visitors are from" loading="lazy">
  </a>
  <figcaption>The Overview on the public deployment, live and unseeded, on 19 December 2026 (UTC): where
visitors came from, and the deployment's figures — in large type everything it has kept since it was
put up, and on the line beneath, for the most part the last 24 hours (the table below says which is
which). Visitor addresses, the service ports and the times of day are masked.</figcaption>
</figure>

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

[The Overview](overview.md) says what each figure counts.

## That evening — the last 24 hours as they stood

| The last 24 hours, that evening | |
|---|---|
| Visitors | 262 addresses, from 32 countries — most from the United States, then the Netherlands, the United Kingdom and Belgium |
| Requests | 825, on the decoy surfaces |
| Shapes | 40 request shapes that two or more addresses asked; the widest, the root of a web surface asked with `GET`, by 130 addresses over 18 hours |
| Hunts | 223 requests matched 28 of the hunt classes, from 74 addresses: path traversal, the common probes, exposed settings files and git repositories, a phpinfo probe, and a known server-side request forgery in one inference server's API |
| The AI surfaces | 50 addresses made 189 requests to the surfaces that answer as inference servers; one scanner that maps exposed LLM services sent 76 of them |
| Research scanners | 9 addresses came with a research scanner's user agent, and the console names them for what they are |

## Hunts — what visitors probed for

<figure class="bs-figure">
  <a href="../../assets/screens/internet/hunts.png">
    <img src="../../assets/screens/internet/hunts.png" alt="Hunts on the public deployment: the last 24 hours' matches of each hunt class, hour by hour, and the classes most matched first" loading="lazy">
  </a>
  <figcaption>Hunts on the public deployment — 223 matching requests across 28 hunt classes, the matches of
each class hour by hour, and the classes most matched first. The clock and the timestamps are
masked.</figcaption>
</figure>

[Hunts and Waves](hunts-and-waves.md) says how the view is read.

## Waves — one shape, many addresses

<figure class="bs-figure">
  <a href="../../assets/screens/internet/waves.png">
    <img src="../../assets/screens/internet/waves.png" alt="Waves on the public deployment: forty request shapes asked by two or more addresses, each cell an hour" loading="lazy">
  </a>
  <figcaption>Waves on the public deployment — 40 shapes that two or more addresses asked in the last 24 hours,
each row a shape and each cell an hour, the brighter the more it was asked. The clock and the
hour labels are masked.</figcaption>
</figure>

## The request ledger

<figure class="bs-figure">
  <a href="../../assets/screens/internet/traffic.png">
    <img src="../../assets/screens/internet/traffic.png" alt="Traffic on the public deployment: the filters above, the charts of clients, surfaces and status codes, and the newest rows of the request ledger below, visitor addresses masked" loading="lazy">
  </a>
  <figcaption>Traffic on the public deployment — every request, every surface: the console's filters above,
its charts of clients, surfaces and status codes, and the newest rows below, among them a login page
probed on the surfaces that answer as inference servers and malformed requests answered with `400`.
Visitor addresses, the service ports and the times of day are masked, and so is one client's name.</figcaption>
</figure>

[The request ledger](request-ledger.md) says what each row holds.

## One address

<figure class="bs-figure">
  <a href="../../assets/screens/internet/address.png">
    <img src="../../assets/screens/internet/address.png" alt="One address on the public deployment: its kind, totals, origin and outside reputation, the rules its requests matched, the signals it raised, a timeline, and its requests" loading="lazy">
  </a>
  <figcaption>An address on the public deployment — every address on every page opens one. A visitor seen for
the first time, out of one network in the United States, asked a web surface four times; two of its
requests matched four rules — an exposed Git repository, a GeoServer web interface, a
version-control IDE probe, and the common probes — and it raised no detector signal. Visitor
addresses, the service ports and the times of day are masked.</figcaption>
</figure>

[The address page](address.md) says what each panel holds.

## The attackers list

<figure class="bs-figure">
  <a href="../../assets/screens/internet/attackers.png">
    <img src="../../assets/screens/internet/attackers.png" alt="The attackers list on the public deployment: one card per address with the family it was read as, its events by channel, and its kill-chain coverage" loading="lazy">
  </a>
  <figcaption>The attackers list on the public deployment — one card per address: the family its last request
was read as, how many events it brought and how many by each channel, and its kill-chain coverage.
Research scanners are folded out of the list, as out of every figure. Visitor addresses, the service
ports and the times of day are masked, and so is one client's name.</figcaption>
</figure>
