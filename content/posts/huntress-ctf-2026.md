+++
title = "Fall CTF season: Huntress, SentinelOne, and Operation Cymbal: Cold Room"
date = 2026-12-02
draft = true
tags = ["competition", "ctf"]
description = "Three CTFs in one fall: an AI-arena Huntress CTF with first-timers, a SentinelOne challenge, and a Google SecOps investigation with Hack The Box."
+++

This fall turned into CTF season. I played three very different events: Huntress CTF with a team of first-timers, a SentinelOne CTF, and Operation Cymbal: Cold Room, a Google SecOps investigation run with Hack The Box. Between them I touched malware triage, scripting, threat hunting, and SIEM investigation, which is a pretty good map of where I am right now.

<!-- Optional: screenshots of scoreboards or completion pages (crop out other players' names).
![Huntress CTF scoreboard](/images/ctf-fall-2026/huntress.png) -->

## Huntress CTF: an AI arena and a team of first-timers

October was Huntress CTF month. I've played a lot of CTFs, but this one was different in two ways.

First, I brought a few friends along, and for all of them it was their first. Before day one I put together a setup checklist for the team: a Kali VM, a clean snapshot, and a few ground rules about handling malware samples. We gave every challenge its own Discord thread so notes and dead ends stayed in one place, and so the newer players could see how a solve actually comes together.

Second, the format surprised all of us. This year's Huntress CTF was an AI arena. Instead of downloading challenges and solving them locally, players worked through a Game Master API from an "AI Homebase" VM, with timed Time Trial and Mastery rounds. A lot of my prep ended up being less useful than I'd planned, and a lot of the work turned into scripting.

**Challenges that stood out**

- **Warmups.** Layered encodings, like base64 and ROT13 stacked on top of each other, delivered in sets against the clock. I wrote a small Python solver that fetched each set, checked its SHA-256 hash before doing anything with it, decoded it, and submitted the answer. The hash check paid for itself when it caught a download problem before I submitted a wrong answer.
- **Looks Can Be Deceiving.** A file-identification challenge built around magic bytes. The extensions told one story, and the first sixteen bytes of each file told another. It's a simple idea, but it's exactly the habit that matters in real triage: never trust a file extension.
- **Script Analysis.** Classifying malicious scripts by behavior (resource hijacking, data collection, ransomware-style activity) and mapping them to MITRE ATT&CK. [One sentence on what you found interesting or tricky.]

**The lesson I'll keep:** look at the raw response before writing code against it. I lost time early on by assuming how the API delivered files instead of inspecting what it actually sent back.

**Playing with first-timers:** [Your take: what clicked for your friends, what they found hardest, and whether they're coming back next year.]

## SentinelOne CTF

[Event name and dates, e.g. "SentinelOne's [name] CTF, [dates]".]

[Two or three sentences: the format (threat hunting, IR scenario, etc.), whether you played solo or on a team, and how you placed if you want to share it.]

**What stood out:** [One or two challenges or moments: what they asked, and what cracked them.]

**What I learned:** [One takeaway, especially anything that connects to your SOC work or to SentinelOne's tooling.]

## Operation Cymbal: Cold Room (Google SecOps × Hack The Box)

The last one was the Google Cloud Security Community's CTF with Hack The Box, which ran from October 29 to November 1. It was a 72-hour investigation: working inside a Google Security Operations instance, the goal was to separate attacker activity from normal noise and rebuild three intrusions.

This one felt closest to my day job. There was no exploiting and no reversing, just logs, queries, and building a timeline you could defend.

[Two or three sentences: how far you got, what your approach was (e.g. starting from one indicator and pivoting outward), and what Google SecOps was like to work in compared with tools you know.]

**What stood out:** [One moment, e.g. the pivot that broke an intrusion open, or a query that finally surfaced the attacker.]

**What I learned:** [One takeaway.]

## Three events, one pattern

Looking back, each event exercised a different side of the same job. Huntress was about triage and automation, SentinelOne was [fill in], and Cold Room was pure investigation. Together they're the reason I don't see offense and defense as separate tracks: knowing how an intrusion unfolds is what lets you reconstruct one from the logs, and the other way around.

## What I'd do differently

- [e.g. Read the format announcement closely before building a setup around assumptions.]
- [e.g. Keep a running notes file per challenge from minute one.]

## Next up

I'm also working through NSA Codebreaker this season. That write-up will come once the challenge closes and I've confirmed the rules on what can be shared.

— Missy
