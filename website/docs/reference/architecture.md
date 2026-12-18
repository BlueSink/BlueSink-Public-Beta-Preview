# Architecture

BlueSink is a three-container deployment: a **victim** full of instrumented decoys, an
**Observer** dashboard that ingests every event into Postgres, and the **attacking agent** —
any LLM-driven pentest stack — which only sees a convincing corporate attack surface.

## The Brain

Every request that touches a decoy passes through the victim's brain: **fingerprint +
detector + kill-chain tracker**. It classifies the visitor (AI agent / human / scanner),
tracks which kill-chain stages they have reached, and decides the response level per the
current posture. See [Events, kill chain & verdicts](../guide/events.md).

## Observer

The Observer is a Go service with a Postgres backend and an embedded single-page dashboard:

- **Overview** — defense assessment, decoy surface map, kill-chain progress, token-burn
  tracker, live event stream over SSE, sabotage objectives, attacker profiles
- **Engagements** — every attacker IP tracked as a full task with lifecycle, severity-graded
  findings, per-burst sessions, and a deterministic markdown report; each engagement nests
  its own Live Ops wire diagram (React Flow, edges animated while traffic flows)
- **Active Defense console** — manual posture override (OBSERVE → LOCKDOWN), live toggles on
  every detection rule, clickable detection log
- **Defender agents** — 9 built-in agents with editable prompt templates and 55 bound tools,
  event-driven triggers that fire the moment something is detected

See [Find your way around](../guide/dashboard.md) and the
[AI Defense system](../guide/ai-defense.md).

## Defender LLM

The Observer ships with an LLM-powered threat analyst whose model profiles persist in
Postgres and survive restarts. It pulls live attack data, classifies the attacker, and
returns recommended countermeasures — every analysis stored as history. It runs against a
local model by default, so no attack telemetry ever leaves your network.
