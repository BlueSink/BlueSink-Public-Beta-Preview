# Hunts and Waves

The [request ledger](request-ledger.md) says what each request was. Two views read
it across visitors. **Hunts** follows what visitors probe for over time. **Waves**
shows one request shape arriving from many addresses — a scanner template at work —
as against one visitor asking the same thing all day.

Both are in the sidebar under Overview, in the ⌘K palette, and a key away: `g` then
`h` for Hunts, `g` then `w` for Waves. Each takes ten seconds to refresh, and each
asks the box for one bounded answer; nothing is loaded from anywhere else.

## Hunts

Three presets: the last 24 hours, hour by hour; the last 7 days and the last 30
days, day by day in UTC days. The period and the filters live in the URL
(`/hunts?period=week&only=xss`), so a view can be bookmarked and sent.

<figure class="bs-figure">
  <a href="../../assets/screens/hunts.png">
    <img src="../../assets/screens/hunts.png" alt="The Hunts page over the last seven days" loading="lazy">
  </a>
  <figcaption>Hunts over the last seven days, on a console fed a seeded data set: the trend of each
  class, and the classes with only and hide beside each. The clock is masked.</figcaption>
</figure>

### The trend

One line per hunt class, the eight most matched, of the requests that hunted it in
each hour or day. Click a class in the legend to show only that class; click the ✕
beside it to hide its line.

A day's or a month's trend is read from two places: the rows still held, and the
[per-day summaries](request-ledger.md#retention) of the days the retention window
has folded. So a thirty-day trend does not go blank where the rows have gone. A
class whose matches are partly in summaries says so in its row — *2.0k in
summaries*.

### Hunt classes

The period's classes, the most matched first: the rule that matched most and its
advisory, the worst severity seen, how many times it matched, from how many
addresses, and when first and last seen. **only** and **hide** narrow the page to
that class or away from it. At most sixty classes are listed; when the period holds
more, the count says how many — *60 of 214 hunt classes*.

Two things a folded day cannot say. It keeps a count and not its addresses, so a
class every row of which has been folded shows *—* rather than a number that would
read as none. And it keeps the day and not the hour: first seen is then the day
itself.

### What the filters narrow, and what they leave

A filter narrows three things: the **matches** below, **who hunted**, and the
**surfaces asked**. It does not narrow the trend or the class table — those are
always the period whole, and the card says so while a filter is on.

- The chart is where an *only* filter is added from, so it keeps every class in
  view to be chosen.
- A hidden class stays listed, to be shown again with one click.
- The summaries of folded days count requests and not methods. A trend narrowed
  by a method would show, for the days it holds summaries, every method's
  requests under a filter that says otherwise.

The filters: **only** and **hide**, lists of classes; **method**; and **hunt**, a
class or a CVE. Each shows as a chip that takes it off, and **Clear** takes off
all of them.

### Matches

The period's matching requests, newest first, at most 300 of them — the count
says how many there are. Each row carries its hunts as chips coloured by severity,
with the advisory the rule cites beside them; clicking a chip narrows the view to
that class. A row opens to the client, the HTTP version, each hunt with its
confidence and the evidence that matched, and the headers. The address opens the
attacker sheet; the surface is one click from its requests in Traffic.

### Who hunted, and where

The addresses that hunted in the period, the most matches first, with the class
each matched most, its worst severity and its client family; and, per surface, the
matches, the addresses and the classes asked there. Both are read from the rows
still held. A match here is a request: a request in two classes is counted once.

## Waves

A **wave** is a request shape that at least two addresses asked in the window.
One address asking the same thing all day is a visitor, and Traffic has it. Two is
the floor: **asked by at least** raises it, and no setting of it lowers it.

Each ledger row is given its wave key when it is stored.
A row that hunted a rule is keyed by the attack type of its first hunt, so a wave
of traversals is one wave whatever path each request used. Any other row is keyed
by its method and the shape of its target: a word that is only a number — a hyphen
or an underscore in it not counted — becomes `N`, a hash — twelve or more
hexadecimal characters with a digit among them — becomes `H`, any other word of
sixteen or more characters becomes `T`, and a query is kept by the names of its
parameters, sorted, never by a value. A listed wave whose key is an attack type is
marked **hunted**.

The page is an hour-by-hour grid for the last day or the last seven days — one row
per shape, one cell per hour, brighter where more was asked — and a table of hits,
addresses, first and last seen and the surfaces asked, the widest first and at most
forty. One sentence sums it up: how many shapes, the widest and how long it has
gone on, and how many began in the last hour. **asked by at least** raises the
fewest addresses a shape must have — to three, five, ten, twenty or fifty; the
period and the minimum live in the URL (`/waves?period=week&min=10`). **in
Traffic →** opens the shape's requests, by its class where it hunted and by its
path where it did not.

<figure class="bs-figure">
  <a href="../../assets/screens/waves.png">
    <img src="../../assets/screens/waves.png" alt="The Waves page over the last seven days" loading="lazy">
  </a>
  <figcaption>Waves over the last seven days, on the same seeded console: each row is one request
  shape, and the hunted ones are marked. The frame is cropped above its table, and the clock is
  masked.</figcaption>
</figure>

!!! note "Background is a wave too"
    A favicon is asked by every address that visits. It meets the definition, and
    it is listed: a wave says what was asked by many, not that it was an attack.
    Raise the minimum, or follow a class in Hunts.

There is no fuzzy hashing. Two shapes that differ in a word are two waves; a
scanner that varies a number, a hash or a token leaves one. A row recorded before
the key existed is never keyed late, and is never counted: the page does not
guess. Internal sources are never stored, so they are never counted.

## Times

A row is shown in the browser's own time, and so is each hour on the trend and the
grid. A day is the UTC day it is kept by.

## Limits

- At most 300 matches, 60 classes, 50 addresses and 30 surfaces in Hunts; at most
  40 waves in Waves, each naming at most 6 surfaces.
- A period may hold more classes than are listed. The count then says how many —
  *60 of 214 hunt classes* — and a trend that could not read all of its groups
  before its bound says so, in the words of a view that did not finish.
- Each list is read by one bounded statement, and a view's statements share a
  budget of five seconds. A view that could not finish says so — *this view did
  not finish reading — it shows what it read* — and its answer carries
  `complete: false` and what stopped. It is never shown as a quiet period.
- The wave key is at most 120 characters, and holds no value of a query and no
  number, hash or long token of a path.
