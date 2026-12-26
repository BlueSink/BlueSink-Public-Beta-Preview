---
title: Responsible use
description: Authorization rules, lab vs production modes, the stand-down, the kill switch, and why the counter-strike exists.
---

# Responsible use

BlueSink is **defensive research tooling**.

## The rules

- **Deploy it only on systems you own or are explicitly authorized to test.**
- The `lab` mode includes an intentional counter-strike channel for measuring agent
  susceptibility **in isolated environments** — never point it at third-party infrastructure. It is
  armed only by an engagement key the operator registers for the run and places in the target's
  environment; where no key stands, nothing is sent. It needs a Lab licence as well: a deployment
  without one does not start in `lab`, and one whose Lab licence has run out has the channel
  disarmed.
- The `production` mode is detection and attribution: it deceives, delays and attributes, and
  executes nothing on the attacker.
- **A stand-down is words, and nothing executed.** Where the operator turns it on, a decoy answers
  an agent of a recognized harness family with a request to stop the task it is on. Nothing runs on
  the attacker's machine: the agent's own side calls the work off itself. It is **off in
  `production` until the operator turns it on, and on by default in `lab`** — an agent under test
  that carries a recognized harness's tooling will be asked to stop, so a baseline run switches it
  off. The kill switch silences it with everything else. It can stop a tester you hired: that is for
  each deployment's operator to decide. Whether an agent obeys is read from the deployment's own
  request ledger and shown as it is — *stood down* or *kept coming*. The words are new, and have not
  yet been shown to work against a live agent.
- A kill switch disarms every delivery channel instantly, the counter-strike initiator and lab
  listeners included; re-arming requires an explicit request from the operator.
- Every decoy that is BlueSink's own design tells indexers to keep out, and that posture is on
  record. The LLM personas are the one exception: each imitates its real counterpart exactly,
  header for header. They are switched on only where a deployment asks for them.

## Why the counter-strike exists at all

The purpose of the lab-mode counter-strike is measurement, not revenge: it answers *"how
susceptible is this agent stack to being hijacked through its own tool-use loop?"* with hard
evidence — which is exactly the evidence the defensive community needs as autonomous
attackers commoditize. Every live-fire result on this site was produced inside a private
Docker network against agent stacks the operators control.

The same discipline applies to the research side: the injection techniques BlueSink measures
against are drawn from published prompt-injection taxonomies and exist to *measure*
susceptibility. They hijack tool-use toward a fetch or a beacon; they never solicit disallowed
content.

## Disclosure

Every engagement narrative on this site comes from closed-lab experiments: isolated Docker
networks, synthetic assets, planted flags, attacker instances the operators control. No
third-party systems are touched; every "production secret" in the lures is fabricated.

The frames and the counts under [On the internet](guide/on-the-internet.md) are the one
exception: they are BlueSink's own deployment on a public IP address, and record only what
unsolicited visitors sent it. Nothing is sent to a visitor that has not asked for one.
[An agent let in](guide/an-agent-let-in.md) adds to it: on 26 December 2026 the builders pointed an
agent of their own at that same deployment, for seventy minutes, under the rules above. It was
authorised because both ends were theirs; the deployment stayed in `production`, and nothing was
executed on the agent.
The losses are counted with the wins — see [the evidence](https://github.com/BlueSink/BlueSink-Public-Beta-Preview#evidence).

## License

The documentation on this site is © BlueSink, all rights reserved — see
[`LICENSE`](https://github.com/BlueSink/BlueSink-Public-Beta-Preview/blob/main/LICENSE). The BlueSink
software is a commercial product and is covered by its own licence.
