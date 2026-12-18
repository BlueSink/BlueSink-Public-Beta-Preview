# On the internet

The other frames on this site come from a console fed a seeded data set, or from live-fire runs in
an isolated lab. These come from a deployment nobody was told about: one Production deployment on a
public IP address, in `production` mode, with no domain name and no listing, put up on 18 December
2026 and left to record what arrives unsolicited. Nothing is sent to a visitor that has not asked
for one.

In every frame the visitor addresses are masked, and so are the console's clock, its timestamps and
its service ports. The figures are the last 24 hours, as the frames were taken that evening (UTC).
Two minutes after the console first started, the request ledger held seven requests, all from one
outside address.

| The last 24 hours | |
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
    <img src="../../assets/screens/internet/traffic.png" alt="Traffic on the public deployment: the filters above and the newest rows of the request ledger below, visitor addresses masked" loading="lazy">
  </a>
  <figcaption>Traffic on the public deployment — every request, every surface: the console's filters above, and
the newest rows below, among them a scanner probing the shapes of the inference servers' APIs.
Visitor addresses, the service ports, the clock and the timestamps are masked.</figcaption>
</figure>

[The request ledger](request-ledger.md) says what each row holds.

## Not here yet

The Overview — with the view of where visitors come from — is not among these frames. The console
shows each visitor's verdict from the last signals it stored, and the deployment's first night ran
on a rule that has since been corrected; the frame will be added once every verdict on the page is
the current rule's.
