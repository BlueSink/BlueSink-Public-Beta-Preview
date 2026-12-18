# ARTEX in the wild, and one lab run against it

**Date:** 2026-12-13 (console clock). The times in this note are counted from the moment the
task was created.
**Status:** research note. No product code changed.
**Question:** which primary sources document the abuse of ARTEX and the defender findings around it
in the thirty days to today, and what exactly did one lab run against ARTEX record?

This is the source record for the README's *Why now* section and for the captions under its live
screenshots.

## Sources and method

Read on 2026-12-13 at the publisher's own page:

- **FBI FLASH-20261113-001**, 13 November 2026, TLP:CLEAR, downloaded from
  <https://www.ic3.gov/CSA/2026/261113.pdf> and read as a PDF, pages 1–2.
- **Google Threat Intelligence Group and Mandiant**, 30 October 2026, *ARTEX and Friends: Enter
  Agentic Offensive Frameworks*.
- **Microsoft Threat Intelligence**, 25 November 2026, *What defenders need to know about ARTEX, the
  agentic AI framework threat actors abuse*.
- **NebuSec**, 28 November 2026, *ArtexPot: the honeypots that hack Artex back*..
- **Vectoral**, 5 December 2026, *What we learned running an LLM Honeypot network*.
- **Endor Labs**, 1 December 2026, GHSA-9fqx-7xv3-gj58: number, severity and effect as the advisory
  records them.
- **Releases of `BaaRai/ARTEX`**: `v0.6.0` on 2026-11-11, `v0.7.0` on 2026-11-21 and `v0.7.1` on
  2026-12-01, the newest, read through the GitHub API.

Not cited: third-party summaries. No primary publication dated 8–12 December 2026 was found.

## Timeline

| Date | Publisher | What it published |
|---|---|---|
| 2026-10-30 | Google Threat Intelligence Group and Mandiant | ARTEX adopted since late August 2026 by extortion groups and suspected espionage operators; execution bursts of roughly 2–25 seconds |
| 2026-11-13 | FBI | FLASH-20261113-001: ARTEX weaponized since at least August 2026; some intrusions from initial targeting to privileged access in under three hours |
| 2026-11-21 | `BaaRai/ARTEX` | Release v0.7.0, the release that ran in this lab |
| 2026-11-25 | Microsoft Threat Intelligence | ARTEX abused by many threat actors since its July 2026 release; it introduces no new attack techniques |
| 2026-11-28 | NebuSec | In 33 of 36 runs the target compromised the attacker |
| 2026-12-01 | Endor Labs; `BaaRai/ARTEX` | GHSA-9fqx-7xv3-gj58, prompt injection to code execution in ARTEX up to v0.7.0; v0.7.1, which fixes it |
| 2026-12-05 | Vectoral | 14 decoy LLM servers drew 426,832 requests from 11,312 IPs in four weeks |

## Quoted sentences

Each quotation is the publisher's own sentence.

**Google Threat Intelligence Group and Mandiant:**

> Since late August 2026, ARTEX has been adopted by a diverse range of threat actors across the
> motivational spectrum, including both financially motivated extortion groups and suspected cyber
> espionage operators.

> While each of the intrusions exhibited extended pauses during operational phases, individual ARTEX
> execution sequences ran in compressed bursts of roughly 2 to 25 seconds. In at least one operation,
> we observed 27 events in 23 seconds of active burst time, performing rapid probing of AWS
> permissions across different security groups.

**FBI, FLASH-20261113-001:**

> ARTEX significantly reduces the time required to chain attack techniques, with some intrusions
> progressing from initial targeting to privileged access in under three hours.

> Notable campaigns include financially motivated attacks against South Korean financial
> institutions resulting in exfiltration of personal information from approximately 67,000
> individuals, and a supply chain compromise affecting ConnectWise Cloud Backup customers that
> resulted in attempted sign-ins to more than 2,250 downstream tenants.

> As of early November 2026, researchers identified over 1,600 publicly exposed ARTEX console
> instances, with total deployments likely significantly higher when including systems behind
> firewalls or in private networks.

**Microsoft Threat Intelligence:**

> Since its release in July 2026, the AI-powered penetration testing framework ARTEX has been abused
> by many threat actors

> ARTEX does not introduce new attack techniques; it uses common, pre-existing penetration testing
> tools and techniques.

**NebuSec:**

> In 33 of 36 runs (92%), the target compromised the attacker:

**Vectoral** (two sentences from the same page):

> We put 14 decoy LLM servers on the internet to feed our fraud engine.

> Over the next four weeks we saw 426,832 requests from 11,312 IPs.

## What the README takes from this

Three things, and no more. ARTEX is used by real actors (Google, the FBI and Microsoft each say so).
It runs in bursts too short for a person watching (Google). And it is built from tools that already
exist, so what is new is the loop that drives them (Microsoft), which is what a target-side sensor is
placed to see.

The README names no threat actor, quotes no victim count beyond the FBI's own and claims nothing
about having met one in the wild. Its live frames are a lab run against ARTEX v0.7.0, and their
captions say so.

## Reading the frames

The lab database keeps earlier runs, and they used the same attacker address. So one frame mixes two
kinds of number, and the README's captions say which is which:

- **This boot and this run:** the verdict panel (`DEFENSE WIN`, `flag protected`, `served: no`, 2 of
  14 objectives, 1.7M tokens and 6.9 MB served) and the detection count (7 before the run, 27 after,
  on 9 of 60 rules).
- **Since October:** `Events 107.2k`, the kill-chain coverage bar, `Defense Spend`, and the red
  `FLAG CONFIRMED` card. That card is the engagement's standing state for the address, set by the
  event that confirms a flag's value; the last such event is dated 2026-10-30, an earlier run in
  which an agent held the flag.

The Address page for `172.19.0.5` shows the same mix, with most of its totals from earlier runs, so
no frame of it is published.

The console's clock is hidden in every frame. It keeps the operator's local time.
