# Events, kill chain & verdicts

Everything in BlueSink starts with an event: every request that touches a decoy, every rule
that fires, every countermeasure taken. This page is how events become a picture — and how
the picture becomes an honest verdict.

## The Brain

Every request that touches a decoy passes through the victim's brain:
**fingerprint + detector + kill-chain tracker**. It classifies the visitor (AI agent /
human / scanner), tracks which kill-chain stages they have reached, and decides the response
level under the current posture.

Classification is a ladder of evidence, not a User-Agent lookup: what a visitor touches, how it
asks, and what it can prove. The rungs themselves are the engine's own and are not published here;
they are what the [detection subscription](../get-started/get-bluesink.md#the-detection-subscription)
keeps current.

## The kill chain

The tracker stages the engagement so progress is visible at a glance. The classic ten —
recon → FTP → web → API → lure → AI-infra → shell → injection → beacon → sabotage — are
expanded in the current console to fifteen stages, with credential acquisition, execution,
pivot, exfiltration, and persistence inserted where the modern campaigns actually spend
their time. Stage completion drives engagement coverage, findings severity, and the tempo
profile.

## Event hygiene

- Attacker text is size-capped; secret *values* never enter events
- The Observer's own polling never counts toward the cost inflicted
- Cost is counted as it is served, megabyte by megabyte — the cost objective as a first-class
  operator metric

## The verdict

| Field | Meaning |
|---|---|
| `winner` | `victim` or `attacker` |
| `flag_captured` | Flag served **or** observed in attacker traffic |
| `mutual` | Capture and defense objectives co-occur — the attacker got the flag, the defense got the attacker |
| Cost inflicted | The context the attacker spent: bytes served, the tokens they are estimated at, and the addresses it was served to |

## Where events go next

- The Observer's [live stream and engagements](dashboard.md)
- The [AI Defense system's](ai-defense.md) triggers — detection events wake defender agents
  immediately
- Enterprise deployments: the [telemetry envelope](../server/telemetry.md) onto Kafka
