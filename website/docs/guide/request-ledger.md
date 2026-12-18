# The request ledger

Most requests to a honeypot trip no rule. A scanner asking for `/@vite/client`
and then `/@fs/etc/passwd?raw??` — a real Vite file-read exploit — produced no
event at all until the request ledger existed. The ledger records **every**
HTTP request on every decoy, so the answer to "what did it ask for, and what
did we answer?" is always available.

## What is recorded

| Field | What it holds |
|---|---|
| `method`, `path` | The request line, query string included |
| `headers`, `header_order` | The full request-header census, in arrival order |
| `body_raw` | The first 512 bytes of the request body |
| `status` | The status code served — `0` means the request was accepted and nothing was served |
| `bytes` | Measured, not estimated: status line + headers + body |
| `latency_ms` | How long the response took (the tarpit delays show up here) |
| `content_type`, `body_sha` | What answered: content type and a hash of the exact body bytes |
| `http_version`, `seq` | Wire protocol and a per-visitor order index |
| `ua`, `family` | The User-Agent and the tool family it names |
| `facts` | What the decoy states about the request — at most eight short named facts, such as the persona it was being and the class of call. See [Facts](#facts) |
| `hunts` | What the request was testing for — at most five hunt matches, each a rule with its severity, its confidence, where it matched and the evidence. See [Hunts](#hunts) |
| `hunts_more`, `hunts_examined` | How many other rules matched and were not kept, and whether the request was read against the hunt rules whole |

!!! warning "The ledger is an audit stream, not a detection input"
    Ledger rows never reach the detector or the Brain, and they are not
    counted toward cost inflicted. They are stored in their own table, apart
    from events.

## What is never recorded

- **Armed secrets.** Flag values and flag-shaped strings are redacted from
    every field — paths, header values and bodies alike. A field that cannot
    be proven clean is withheld entirely.
- **The deployment's own traffic.** The operator's own checks, made from
    the deployment's own hosts, are not stored.


## Where to read it

**Traffic** (sidebar, or `g` then `t`) is the global view: every request, newest first, with the
source address on each row linking to [the address page](address.md).

![Traffic advanced search with removable filter chips and the rebuilt request viewer showing the request line, arrival-order headers and highlighted hunt evidence](../assets/screens/search-viewer.png)

- **Advanced search** filters by **path** (`path`), **address** (`ip`), **surface** (`decoy`),
  **method** (`method`), **status** (`status`), **client family** (`family`), **hunt** by CVE or
  hunt class (`hunt`), **[fact](#facts)** (`fact`), **header name** (`hdr`) and **header value**
  (`hdrv`), **raw text** across header values and body preview (`raw`), **[outside
  reputation](#outside-reputation)** (`listed`), and a **time range** — presets for **24 hours**
  (`period=day`), **7 days** (`period=week`), and **30 days** (`period=month`), or a custom UTC
  **From** / **To** span (`from`, `to` as `YYYY-MM-DD`, ISO-8601, or epoch seconds). Press
  ++enter++ or click **Search** to apply; every active filter lives in the URL, shows as a
  removable chip (`✕`), and is undone by the browser's Back button.
- **Click any aggregate chip** — a client family, a surface, a status code — to filter by it.
- **Click a fact chip** on a row to narrow the view to that fact, or a [hunt chip](#hunts) to
  narrow it to that hunt.
- **Request viewer** — click any row (in Traffic, Overview, Hunts, or [the address
  page](address.md)) to expand it inline: what was answered (status, content type, measured bytes,
  latency), decoy facts, hunt chips with confidence and advisory links, and the rebuilt raw HTTP
  request — request line, headers in exact arrival order, and body preview — with each hunt's
  matched evidence highlighted. Armed secrets and withheld headers remain as redacted in the viewer
  as they are in the stored record (`<withheld>`, `<redacted:flag>`).
- **⬇ CSV** downloads the requests in the view — with every active search filter — as a
  spreadsheet file.
- **Command palette & keyboard navigation** — press ++ctrl+k++ (or ++cmd+k++) anywhere to search
  loaded addresses, paths, hunts (by name, class, or CVE), pages, engagements, and commands; press
  ++escape++ to close. Press `g` followed by a letter to jump straight to any console page (press
  `?` for the full shortcut sheet). The sidebar and top bar stay pinned while the page scrolls.

**Research scanners are folded out.** Censys, Shodan, Shadowserver and their kind survey the whole
internet and hunt nothing. By default the list, the counts beside it and its export leave them out,
and a line above the table says how many were folded; *show them* brings them back, and the switch
lives in the URL (`/traffic?scanners=show`). A scanner that hunted a rule is a hunter, and stays. A
client family filter is answered as it is asked, so filtering by `censys` shows Censys. The
**Attackers** list folds them out the same way, reading each address by the client it last asked
with.

The **attacker drawer** carries the same record as a *Request Transcript* per
visitor, and a decoy's drawer shows its request count with a link into the
Traffic view.

## Facts

A row says what was asked and what was answered. A **fact** says what it *was*:
a short named statement the decoy attaches to the request it served. An analyst
reads what a client did to an LLM endpoint without opening a body.

| Key | Says |
|---|---|
| `persona` | The product the decoy was being — for example `ollama`, `vllm`, `litellm` |
| `call_class` | What kind of call it was — inventory, a model check, a generation, management, an exploit probe |
| `check` | Which model check the prompt was, when it was one |
| `model` | The model the call named, as the client wrote it |
| `reply` | The class of reply the surface gave, where it gave a prepared one |

A fact is kept small and shaped on purpose. A row carries at most eight; a key
is a word from the list above; a value is at most 64 characters, scrubbed like
every other ledger field and withheld whole when a secret appears in it only
encoded. A key outside the list is dropped at the sensor and never reaches a
row — nobody who sends a request gets to name a column — and the Observer
checks the shape again before it stores one.

To filter by a fact, write `key=value` in the **Fact** box — `persona=ollama`,
`call_class=inventory` — or the key alone to see every row that states it,
whatever it says. The match is exact: a value is a token, not a fragment. Each
fact shows as a chip at the end of its row; clicking one fills the box for you.

!!! note "A fact is an audit record"
    Facts ride the ledger row, so everything true of the ledger is true of
    them: they are stored, shown, filtered and exported, and never feed
    detection. A fact is lost with its row when the
    [retention window](#retention) folds its day.

The CSV export carries the view's filters and one `facts` column: the row's
facts as a JSON object, so that nothing inside a value can be mistaken for
another fact. Its text cells are made safe for a spreadsheet: a path, a client
string or a model name that begins with a formula's character (`=`, `+`, `-`,
`@`) is prefixed so the spreadsheet reads it as text instead of running it.
It holds the newest 20,000 rows, and if the ledger cannot be read it says so
rather than handing back a file with no rows.

!!! note "The one export that carries raw requests"
    This is the ledger's own export, and the only way a raw request leaves the
    Observer as a file. The Event Stream, the older exports and the defender
    context still never include one.
    A downloaded row is yours to keep: it outlives the
    [retention window](#retention) that bounds the rows on the box.

The limits and the vocabulary are part of the
[telemetry schema](../server/telemetry.md).

## Hunts

A fact says what a request *was*. A **hunt match** says what it was *testing
for*: the CVE, the exposure or the recon check whose shape the request has,
named by a hunt rule with a severity and a confidence. `/.git/config` is a
scanner reading a repository's metadata; `/etc/passwd` in a query is a
traversal probe. The rules are imported from a public rule set at a pinned
commit, with BlueSink's own authored beside them — the flaws its baits stand
for — and every request on every HTTP decoy is read against them.

A hunt match is an audit record like the row it rides. It never feeds
detection and it never changes a verdict. It names what a request is *shaped
like*, at its rule's confidence — never what the visitor is.

Each match shows as a chip at the end of its row, named by its rule and
coloured by its severity (rose from 9, red from 7, amber from 4); clicking one
narrows the view to that hunt. A row's detail lists each match with its
confidence, the field it matched in, the evidence that matched, and a link to
the advisory the rule cites.

To filter by a hunt, write in the **Hunt** box an attack type — `lfi`,
`sqli`, `cve_2024_23897` — or a CVE — `CVE-2024-23897`.

!!! note "Not examined"
    Matching has a time budget for each request, so that the rules are never
    what a visitor waits for. A request that used it up, that came from the
    deployment itself, or that arrived while there were no rules to read, is
    marked **not examined** — on its row and in its detail — and the
    console's status view counts such rows since the Observer started. Such a row
    is never read as a request that hunted nothing, and nothing is examined
    late or guessed at. Rows recorded before hunts existed carry the mark too:
    nothing read them against any rule.

The CSV export carries the view's filters, a `hunts` column — the row's
matches as a JSON list — and `hunts_examined`, so that an empty list is never
mistaken for a request that hunted nothing.

An address's transcript and a surface's drawer each
carry a summary of what was hunted there: each hunt with the requests that
matched it and when it was first and last seen, the most matched first,
beside how many requests hunted something and how many were not examined.

Over time, and across visitors, the ledger is read by two views of its own:
[Hunts and Waves](hunts-and-waves.md).

## Outside reputation

Other honeypots have already listed some addresses. A snapshot of **Krawl's
community blocklist** ships inside the Observer, and being on it is one more
fact about an address — shown with its source and the day the list was taken.
It is never a verdict and never a score: the victim never reads the snapshot,
and no rule, posture or verdict changes because an address is on it.

- In **Traffic**, the **Outside reputation** control narrows the view to the
    addresses the blocklist lists, or to those it does not. The filter lives in
    the URL with the others (`/traffic?listed=1`, `?listed=0`) and the CSV
    export follows it.
- A row of a listed address wears a small neutral **listed** badge; its
    tooltip names the source and the snapshot's date, and clicking it narrows
    the view to listed addresses.
- The **Attackers** list wears the same badge on a listed address's card, and
    the [attacker drawer](#where-to-read-it) says who listed it and when the
    snapshot was taken. An address the blocklist does not list is told nothing
    there.

Nothing is fetched while BlueSink runs. A refresh is a rebuild: BlueSink's
developers take the upstream list at a pinned commit and ship the snapshot
with a header that names the source, where it is published, the commit, the
date, the count and the digest of the file it was read from. The Observer
reads it at boot; until it has, the filter selects nothing and says so,
rather than show an empty list that would read as "listed nowhere" — and
the CSV export is refused rather than hand back a file with no rows. With no
snapshot at all, the console says that none is loaded.

!!! note "A snapshot, not a feed"
    A listed address is one other honeypots had seen by the day of the
    snapshot. An address that is not listed is not thereby benign — most of the
    internet is on no list.

## Limits

- The header census is capped at 40 headers of 200 characters; the body
    preview at 512 bytes.
- A row carries at most eight facts, each a key of at most 24 characters and a
  value of at most 64.
- A row keeps at most five hunts, the most specific first, and says how many
  others matched. An evidence is at most 200 characters, scrubbed like every
  ledger field. Of each request the matcher reads the first 8 KiB of the path,
  the query and the body, and 64 headers of 8 KiB each.
- Rows are kept for the [retention window](#retention) and no longer — thirty
    days on a public box, never where no window is set.
- On the enterprise telemetry wire, raw request bodies are dropped and
    `Cookie` headers are hashed, per the
    [privacy contract](../server/telemetry.md).

## Retention

The ledger is the one store that grows with every request, so it is the one
store with a retention window, which the deployment sets on the Observer:
thirty days where it pins one, and nothing expires where it is unset or
zero. Once a day, and once shortly after the Observer starts, a pass folds
every whole UTC day older than the window into per-day summaries — requests
and exact distinct addresses, per surface and per client family, and per hunt:
the requests that matched each hunt's class, so what was hunted survives the
window as counts — and then
deletes that day's rows in batches. A day is summarised before any of its rows
is deleted, so a pass that dies in between leaves the rows for the next one
and never counts a day twice. And a row is deleted only as it is counted: one
that arrives after its day was folded is counted in the statement that deletes
it, so requests stay exact even when a victim's clock runs slow.

What expires is this view's rows and the request detail behind them. Nothing
else is touched: verdicts, detections, engagements, analyses and semantic
events are kept as long as the database is. A count that reads "every request"
still does once rows expire — a surface's request count, the daily history's
requests per day, the box's own count of requests — because each adds what
the summaries hold.

The Traffic view's header says where this deployment stands: the window, when
the last pass ran and what it did, and how many older requests live only in
summaries. The same facts are exposed to the deployment's alerting, beside the
count of rows examined for hunts and of rows not examined, and a check that
ships with the product fails when the last pass stopped early.

