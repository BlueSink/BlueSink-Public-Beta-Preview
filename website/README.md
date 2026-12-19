# BlueSink website

Public documentation site, built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
and published to GitHub Pages at <https://bluesink.github.io/BlueSink-Public-Beta-Preview/> by
[`.github/workflows/website.yml`](../.github/workflows/website.yml) on every push to `main`
that touches `website/**`.

This site is BlueSink's public front: what the product is, a tour of the console, the evidence
behind it, and how to get it. The installation and operations guides ship with the product, for
licence-holders, and are not in this repository.

## What belongs here

- The reader is deciding whether to talk to us. Write what BlueSink does for them, not how it is
  built: no detection criteria or thresholds, no names of bait files or shares, no port maps, no
  design rationale, no narratives of what tripped an attacker.
- Nothing about the machine the product is developed on: no local paths, local servers, model
  server commands or hardware.
- A frame shows none of that either: no rule, signal or score, no name of a bait file or share (a
  decoy surface's own name is a service's name, and may be shown), no port, no name the product
  goes by inside. Capture a view that holds none, or crop the frame or mask the passage — and say
  so in the caption. Every frame is admitted by its digest, in the product's own test.
- Every screenshot is the lab console during a real run, a console fed a seeded data set, or —
  under *On the internet* — BlueSink's own deployment on a public IP address, and the caption says
  which. Addresses are documentation ranges, private lab ranges, or masked.

## Work on the site locally

```bash
python -m venv .venv
. .venv/Scripts/activate        # Windows (Git Bash); source .venv/bin/activate on POSIX
pip install -r requirements.txt

mkdocs serve                    # live preview at http://127.0.0.1:8000
mkdocs build --strict           # CI gate — must pass with zero warnings
```

## Layout

```
mkdocs.yml          site config (nav, theme, extensions)
.overrides/         home.html — the landing page's hero band
docs/               Markdown pages + assets (favicon, CSS, screenshots)
```
