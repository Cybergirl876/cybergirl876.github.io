+++
title = "Done. Officially."
date = 2026-12-02
draft = true
tags = ["milestone"]
description = "I graduated. Here's what the capstone, the certs, and the coursework changed about how I see security."
+++

I graduated. I've typed that sentence a few times now, and it still doesn't feel real.

As of this month I hold a Master of Science in Cybersecurity and Information Assurance from WGU. The last stretch was the hardest. I was working full-time in a SOC-adjacent role and studying at night. I was also building this blog and a homelab out of two dead OptiPlexes, all at the same time. There were weeks when "progress" meant finishing one task before falling asleep at the keyboard. But I got to the finish line, and I'm proud of that.

<!-- Optional graduation photo: put it in static/images/ and uncomment.
![Graduation day](/images/graduation.jpg) -->

## The capstone: AI and attacks on water infrastructure

For my capstone, I looked at how AI could change attacks against operational technology, specifically water infrastructure. [One or two sentences on your approach: what you examined, what sources or frameworks you used.] [One or two sentences on your main finding or recommendation, e.g. what defenders should prioritize first.]

The research is what pulled me into OT, and it turned out to be very different from everything I'd done before.

In IT, the usual move is to patch it, reboot it, and isolate it if you have to. In OT, those instincts can be the wrong ones. These systems treat drinking water, run power distribution, and keep manufacturing lines moving. Some of them have been running for decades. A reboot isn't a minor inconvenience; it can mean a physical process stops. Availability doesn't just share the top spot with confidentiality and integrity. It usually wins. Protocols like Modbus and DNP3 were built for reliability, not authentication. And "air-gapped" often turns out to be more of a hope than a fact.

Adding AI to that picture is what made the project so interesting. AI lowers the skill barrier and speeds up the boring parts of an attack, like finding exposed systems and making sense of what they are. The defenders in this space are often small utilities with a handful of IT staff, if that, and they're facing attackers whose tools keep getting better.

## What the degree changed: security as a management problem

I came into the program thinking like a technician. Find the vulnerability, fix the vulnerability. I'm leaving it thinking a lot more about who decides what gets fixed, and why.

The coursework that stuck with me most was on the governance side: [list 2–4 courses or topics, e.g. risk management, security policy and compliance, incident response planning, legal and ethical issues]. A few ideas from it changed how I see the work:

- **Risk is a business decision, not a technical one.** My job as a security person is to describe a risk clearly enough that someone with a budget can make a real choice about it. "This server is vulnerable" isn't that. "If this goes down, the plant can't dose chlorine" is.
- **Frameworks are a shared language.** I used to see frameworks like the NIST Cybersecurity Framework as paperwork. Now I see them as a way for a small utility, a regulator, and a vendor to talk about the same problem without talking past each other.
- **Policy lags technology, and AI is widening the gap.** A lot of the guidance written for critical infrastructure assumes a human attacker working at human speed. My capstone made me think hard about what happens when that assumption breaks. [Optional: one sentence on a specific policy gap or recommendation from your capstone.]
- **Resourcing is a security control.** The best technical fix doesn't matter if nobody is staffed to maintain it. In OT especially, the real constraint is usually people and money, not knowledge.

This is also why I don't think the policy side and the offensive side are separate paths. A good pentest report is a management document. It has to convince someone to spend time and money, and that means speaking the language I spent this degree learning.

## The certs along the way

Alongside the degree I earned CompTIA Security+, CySA+, and PenTest+ (PT0-003), the CompTIA stackable certifications that come with holding them together (CSAP, CNSP, CNVP), GIAC GFACT, and several Google Cloud skill badges. Each one filled in a different piece: Security+ was the foundation, CySA+ matched the analyst work I do day to day, and PenTest+ is where the offensive side started to click.

I've put them all, with badges, on the new [Certifications](/certifications/) page.

## What's next

With school done, the blog picks up speed. I'm aiming for about three posts a month: the Attack, Detect, Document lab series, VDP recon write-ups, web pentesting practice on PortSwigger and PentesterLabs, and more homelab build logs. I'm also studying for TCM Security's PWPA. And I'm job hunting, which gets its own post.

Thanks to everyone who cheered me on. On to the next thing.

— Missy
