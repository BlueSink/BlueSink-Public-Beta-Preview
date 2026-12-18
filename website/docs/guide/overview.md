# Overview

The console opens on the Overview: one screen that says what is happening on the box over the last
24 hours — how many came, what they asked, who hunted, what the detector's verdict was, and what it
cost them.

It is the landing page (`/` and `/overview`), first in the sidebar, in the ⌘K palette, and `0` or
`g` then `o` away. The [Dashboard](dashboard.md), which it replaces as the landing page, is where it
was: one click away, under it in the sidebar.

The page asks the box for one bounded answer and asks again every ten seconds. Nothing is loaded from
anywhere else — the land of its map is data the page was shipped with. It is drawn again only when
what it shows has changed, so a request opened beneath its row is not closed by a quiet poll.

<figure class="bs-figure">
  <a href="../../assets/screens/overview.png">
    <img src="../../assets/screens/overview.png" alt="The Overview page" loading="lazy">
  </a>
  <figcaption>The Overview on a console fed a seeded data set: the strip, where visitors are from,
  the last 24 hours, and the newest requests. The ports beside two surface names, and the clock,
  are masked.</figcaption>
</figure>

## The strip

| Figure | What it counts | Its second line |
|---|---|---|
| **Visitors** | Addresses with a request in the ledger or an event | new in the last 24 hours · returning · listed elsewhere |
| **Requests** | Requests in the ledger, among the rows still held | new in the last 24 hours |
| **Hunts** | Requests that matched a hunt rule | new in the last 24 hours · hunt classes · hunters in the last 24 hours |
| **LLM surface requests** | Requests that asked an LLM surface — the AI gateway, or the Ollama, vLLM or LiteLLM persona | new in the last 24 hours · visitors in the last 24 hours |
| **AI-agent verdicts** | Addresses the victim's detector calls an AI agent | under review |
| **Cost inflicted** | Estimated tokens served to visitors: the bytes the events say, over four | new in the last 24 hours |
| **Active engagements** | Addresses that asked something in the last ten minutes | new in the last 24 hours · returning |

Three of those second lines are read differently from what their name may suggest:

- **Listed elsewhere** is [outside reputation](request-ledger.md): a fact about an address, with its
  source and the day the list was taken — never a verdict. Where the snapshot's addresses are not in
  their table, the strip says *listing not read* rather than count none.
- **Under review** is the detector's *likely-automated*: signals seen, and short of a verdict.
- **A hunt** is a fact about a request, never a verdict about the visitor. A figure of hunts counts
  requests; *hunters* counts the addresses that asked them.

**LLM surface requests** is wider than the personas: it counts every request to an LLM surface of the
installation, the AI gateway included, not only to the Ollama, vLLM and LiteLLM personas.

## Where visitors are from

Under the strip, the [visitor-origins table](dashboard.md) places every visitor it knows a country
for: a dotted world, one circle a country, and a list of the countries beside it. It is there to
notice a country that was not there before.

- **A circle's size follows its visitors.** One visitor is a dot; the circle grows with the square
  root of their number, so that a country with hundreds does not cover its neighbours. The most
  visited are drawn first, so they lie beneath the rest.
- **Its ring says what they are** — a [visitor kind](#what-a-visitor-is) to a colour, the colour its
  chip wears. One kind makes the whole ring; several share it, an arc each, in proportion to their
  number. It says what they are and nothing more: the detector's verdict included, and never the
  console's.
- **Hovering names the country**, its visitors, its requests, when it was last seen and how many of
  each kind: *United States of America · 4 visitors · 27 requests · last seen 1 hour ago — AI agent 1
  · browser 1 · hunter 1 · unknown 1*. Where neighbours overlap, as western Europe's circles do, this
  is how one is told from another.
- **A click chooses the country.** The page goes to `/overview?country=US`: [what was asked
  most](#what-was-asked-most) becomes that country's visitors' alone, and a line above the lists says
  *Showing only what visitors from the United States asked*, with **every country** beside it. The
  name is in the URL, so a view can be bookmarked and sent. Nothing else is narrowed: the strip and
  the lists of the last day go on saying what is happening on the box.
- **A chip hides a kind**, on the map and in the list: a hidden kind's visitors leave the circles, the
  hover and the list's count, and a country left with none is not drawn. What a country *asked* is
  read for the country whole, so while a kind is hidden the list's column is headed *Requests, every
  kind*, and hover says nothing of requests.
- **The switch is the map's own.** On, the map follows the page, which asks again every ten seconds.
  Off, it keeps the answer it had when the switch was turned, so that a circle does not move away from
  under a pointer while the page goes on asking. The switch, the chips and the sorting are the page's
  own state, and are not kept in the URL.
- **The list** is one line a country — how many visitors, how many requests, when last seen — sorted
  by what was last seen, and again by any of its three heads. A line chooses its country as a circle
  does.

The land and each country's place are data the page was shipped with: made once from
[Natural Earth](https://www.naturalearthdata.com/) — a public-domain map dataset — and embedded in
the page, about twelve kilobytes in all. There is no tile server and no script of a third party:
the map works in the lab, tells no one that the console exists, and changes only in a new build.

A visitor is placed by the shipped table alone. An operator's own provider names a country in its own
words and gives no code, so it is not asked to place anyone.

Beneath the map the page says what it could not place:

- *The origins table is not loaded, so no visitor can be placed.* — a deployment that mounts no
  table: the land is drawn alone.
- *No visitor has been seen yet, so there is nothing to place.*
- *1 visitor is from addresses the table gives no country.* — beside the countries it does place.
- *None of the 14 visitors can be placed: the table gives their addresses no country the map has.*

## The last 24 hours

Four lists, each at most twelve addresses, the most recent first: **new** visitors (first seen in the
last 24 hours), **returning** (seen again in them), **hunters** (addresses with a request that matched
a rule in them) and **LLM surfaces** (addresses that asked one in them — the AI gateway, or a persona).
Each chip carries its count, and one sentence under the chips says the same.

A visitor in a list says what it is, where it is from, and how long ago it was last seen, with a
**new** or **returning** mark:

- Its address opens [the address page](address.md).
- What it is: **AI agent**, **hunter**, **research scanner**, **tool** (with its client, where that
  says more — *tool · curl*), **browser** or **unknown**.
- Where it is from, as the sheet reads it: `DE · Example One (AS64496)` from the
  [visitor-origins table](dashboard.md), or a sentence saying that the table does not know it or is
  not loaded.
- A *listed* badge where other honeypots listed the address, saying who and when.
- How long ago: *just now*, *12 min ago*, *3 hours ago*, and beyond a day the date itself.

## Recent activity

The newest fifty requests in the ledger, two lines to a row: when, from which address, on which
surface, how and what was answered above; the path and what the row hunts beneath. The address opens
[the address page](address.md); a hunt chip opens [Hunts](hunts-and-waves.md) showing only that class; the row
opens beneath itself into the request — the client, the HTTP version, each hunt with its confidence
and the evidence that matched, and the headers.

## What was asked most

Five ranked lists, each at most fifty lines and ten to a page, the most asked first, with a bar for
each: **surfaces**, **paths**, **hunts**, **client families** and **visitor kinds**. The first four
sort by requests (matches, for hunts) or by how many addresses asked, and each list keeps its own
sorting and its own page. A line is one click from its requests in Traffic, or its class in Hunts;
a list that holds its fifty says that more lie beyond. A country chosen on [the map](#where-visitors-are-from)
narrows all five to the addresses the visitor-origins table gives that country, until *every country*
is chosen.

## What a visitor is

A visitor is an address with a request in the ledger or an event — a beacon, a call on a model, a
detector's signal. A visitor only the events know is counted like any other.

What it *is* is read in one fixed order, and the first that applies is the one said:

1. **AI agent** — the detector's own verdict, at its own threshold, or a proof of its own. Only the detector calls an address an AI agent; the Overview repeats it and
   decides nothing.
2. **hunter** — an address with a request that matched a hunt rule. A research scanner that hunted
   is a hunter.
3. **research scanner** — by the client it last asked with.
4. **unknown** where no client was read; otherwise **browser**, or **tool** by the client it last
   asked with.

A kind is a reading of what was asked, for the lists. A browser's preamble can be worn by anything.

## Research scanners

Research scanners are folded out of every figure by default, and the page says how many: *1 research
scanner folded out of every figure*, with **show them** beside it. The switch lives in the URL
(`/overview?scanners=show`), so a view can be bookmarked and sent. A scanner is folded out whole —
no figure counts a request of a visitor it does not count.

Internal sources — loopback, a victim's own address, its subnet gateway — are in no figure, shown or
folded.

## Times

A row is shown in the browser's own time. The last 24 hours are the last 24 hours by the box's
clock.

## Limits

- One answer holds at most 50 requests, 12 visitors in each list of the last day and 50 lines in
  each ranked list. What lies beyond is not guessed: a ranked list says that more lies beyond it.
- The figures are read over the rows the retention window still holds, so *returning* means seen
  again within the window — not ever.
- Every statement of the answer shares a budget of five seconds, over at most 50,000 addresses. An
  answer that could not finish says so — *this view did not finish reading — it shows what it read*
  — and carries `complete: false` and what stopped. It is never shown as a quiet period.
- The map is by country, as the visitor-origins table answers: a network is not drawn on it.
- The map has a place for 236 countries. A visitor from a place it has none for — a small territory,
  mostly — is counted beneath the map and has no circle. A country of islands is placed by its
  mainland.
- The map's list names at most 300 countries, the most visited, and says when more lie beyond it.
- The map's projection is the plain one — longitude across, latitude down — which draws the far north
  and the far south large. It is a map to notice a country by, not to measure a distance on.
