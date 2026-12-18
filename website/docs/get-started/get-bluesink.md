---
title: Get BlueSink
description: Editions, licensing and the detection subscription.
---

# Get BlueSink

BlueSink is commercial software. It runs on infrastructure you control, and it is licensed per
deployment.

## Editions

| Edition | For | What it does |
|---|---|---|
| **Detector** | A team that can expose a single port | The Detector API: every request scored, the verdict returned with its evidence |
| **Production** | A host that faces the internet | Every decoy surface, detection and attribution, and the Observer console. It deceives, delays and attributes, and executes nothing on the attacker |
| **Lab** | An isolated network | Production, plus live-fire exercises: the counter-strike channel, behind an engagement key the operator registers per run |

The Lab edition belongs on an isolated network, against agent stacks you control. The
[responsible use](../responsible-use.md) page says why.

## Licensing

A licence is a signed file. Put it with the deployment and it unlocks the edition it names, for
the term it names. The check is made on the host itself: there is no licence server and no
activation call, which matters for a machine whose job is to be attacked.

One that runs out does not stop a deployment without warning. It carries on for fourteen days of
grace, announced in the console, and then the deployment falls back to the Detector edition. A Lab
licence that has run out has the counter-strike disarmed at once: the one channel that acts on an
attacker never outlives its authorisation.

## The detection subscription

Attacks change faster than any release. The subscription keeps the detection engine current: new
detection rules, new harness signatures, new hunt rules and new scanner indicators, delivered to
licence-holders as they are released. Each arrives as a signed pack — a file you place with the
deployment, for nothing is fetched for you — and one whose signature does not verify is refused. A
licence without a subscription keeps working on the engine it shipped with, and one whose
subscription has run out keeps working on the last pack it received.

## What a deployment needs

- **Docker Engine with the Compose plugin (v2).** The images build themselves on first start.
- **A licence file**, for every edition but the Detector. It is placed with the deployment;
  without one, the Detector edition is what boots.
- **Postgres 16** for the Observer, which the Compose file provides.
- **An OpenAI-compatible model endpoint**, local or private, if you want the defender agents'
  threat analyst. It is optional, and with a local model no attack telemetry leaves the host.
- **For the Lab edition:** an isolated Docker network, and an agent stack you control to point at
  it.

## Join the waitlist

Trials are not open yet. When they open, a trial will be a time-limited licence for the Production
edition with the full engine — the same signed file, checked the same way.
[Open an issue in this repository](https://github.com/BlueSink/BlueSink-Public-Beta-Preview/issues/new?template=waitlist.yml)
and say which edition you want to try, and what you would point it at — or write to
[bluesinkhoney@proton.me](mailto:bluesinkhoney@proton.me). No licence is sent until trials open.

## Once you have a licence

The installation and operations guides ship with the product, for licence-holders: the quick
start, deployment, configuration, the ports and API references, and the responsible-use controls.
This site keeps the [product tour](../guide/overview.md) for everyone.
