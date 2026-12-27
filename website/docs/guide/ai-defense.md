# AI Defense system

The Observer isn't just a dashboard — it runs its own defenders. Nine built-in agents, a
catalog of bound tools, and an LLM threat analyst mirror the attacking swarm's architecture
(planner + workers, task tracking, findings) inverted to defense.

<figure class="bs-figure">
  <a href="../../assets/screens/defender.png">
    <img src="../../assets/screens/defender.png" alt="Defender Activity page" loading="lazy">
  </a>
  <figcaption>Defender Activity — its summary figures, and the record of analyses it keeps. The
  frame is cropped to the top of the page.</figcaption>
</figure>

## Defender agents

Nine built-in agents (`/defender-agent`): a goals decomposer, a planner, a console assistant,
a responder, a sentinel that runs the full cycle, a platform assistant, a reporter, a retester
and an auditor. Each has:

- an **editable prompt template**, filled from the live picture
- an optional **per-agent LLM profile**
- a **schedule** — a fixed interval and/or an event trigger (detection / escalation / sabotage).
  An event trigger fires **immediately**, bounded only by the global Advise/Act autonomy.

The **battle picture** in every prompt is a live snapshot of the deployment: its posture, its
busiest engagements and the last quarter of an hour of its events. Each engagement in it carries
the rules its own address tripped over the past day, the most-hit first — and the deployment's
hot rules say that their hits are every visitor's, never one engagement's own.

## Defender tools

55 built-in tools (`/defender-tools`) across 31 read / 16 control / 6 write classes, bound
per agent and enforced at execution: tools that read the situation, controls over the
defense engine, and the records the agents write. Usage is per cycle (at most three a turn),
audited live, and counted.

The tools answer for the engagement they are asked about. The one that reads how far an
engagement has got takes an address and answers for that engagement — asked for none, for the
engagements the picture shows and no others; asked for an address it does not know, it says so.
A lookup that is given no value names the argument it wants, and a result that carries an error
is told to the model as no answer at all.

A tool's description is one text, wherever it is read — told to the model and shown on the page
alike. What you save on the page is what the model is told from then on, and a new version's
wording reaches a description you have not edited at the console's next start. Where the two
differ, the tool's sheet says so, shows what the version ships, and offers it.

## Defender LLM

The LLM-powered threat analyst keeps its model profiles in Postgres, so the configuration
survives restarts, and it runs against any OpenAI-compatible endpoint: a local model or a
private one. From the dashboard's *Defender LLM* view, **Run Threat Analysis Now** has the
analyst pull the live attack picture, classify the attacker (AI agent / human / scanner),
and return recommended countermeasures.

**It runs against a local model by default — no attack telemetry ever leaves your network.**

## Defense sessions & activity

Every engagement automatically opens a **defense session** that closes with an outcome when
the attacker goes quiet. The engagement's Defense tab shows:

- **Live Agent Activity** — a per-engagement cognitive trace: session lifecycle, named
  detections, agent wakes, LLM thinking and every action proposed or executed, streamed live
  beside the raw events
- **Defense session history** and the defender-agent cycles bound to the engagement

## Defender Activity page

`/defender` is the defense's own findings record — everything BlueSink did *to* the attacker:

- **Stat cards** — defender model and role, analyses run, detections fired, posture
  escalations, cost inflicted
- **AI Defender Analyses** — every LLM threat assessment, persisted,
  findings-style rows with severity, classification, sophistication, confidence, the full
  analysis text, recommended responses and attribution; filter and sort; **Run Analysis Now**
- **Active Defense Action Log** — posture escalations with the actions each level engaged,
  kill-switch events, counter-strike outcomes (beacons captured, shell sessions opened,
  objectives achieved, RAG poison acted on), each linked to the attacker's engagement
- **Detection Rules Fired** — rule chips with hit counts, through to the
  [Active Defense console](dashboard.md#active-defense-console)
