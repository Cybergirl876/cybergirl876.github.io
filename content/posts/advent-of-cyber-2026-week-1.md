+++
title = "Advent of Cyber 2026, Week 1 (Days 1–7)"
date = 2026-12-09
draft = false
tags = ["advent-of-cyber", "tryhackme", "ctf"]
+++

Week 1 of TryHackMe's Advent of Cyber is done, and looking back, most of it was one attack told in four parts. Someone harvests names, roles, and email formats from public pages (Day 5). An LLM turns that into a personalized phish for everyone in town at once (Day 6). The phish is convincing enough to get clicked (Day 3). And once a password leaks, reuse turns one breach into many (Day 2). Almost none of it targets machines. It targets people.

Flags are redacted as `THM{....}` throughout.

## Day 1 · Local account persistence

I investigated the local user accounts and Event Viewer to check who logged in as admin. Two event IDs told the story:

- **4624**: a successful logon, which showed who signed in as admin
- **4720**: a user account was created

Together they answer "who got in, and what did they do once they were in?" I then created a new user account, added it to the admin group, and after disabling the account I got the flag.

This is the same workflow I use for identity investigations at work, scaled down to one host. If I were taking it further, the next thing I'd check is **4732**, a member added to a security-enabled local group like Administrators.

## Day 2 · Password attacks, both sides

McSkidy's SOC was flooded with alerts after elf passwords leaked, and this day had us play both attack and defense.

First, password habits and hygiene. I learned about keyboard walks, and about the human tendency to choose what's comfortable over what's unique.

**Breaking in:** we looked at which kinds of passwords could get past a password checker:

- famous password lists
- every word in the dictionary (rockyou)
- a word plus a number or year (`sunshine2019`)
- letter-for-symbol swaps (`Pa55w0rd`)
- trying every combination

**The Stalker's Notebook:** we looked through five social media profiles and guessed what each password could be from the victim's public posts.

**The Spare Key:** an elf's email and password leaked in a breach, and I credential-stuffed them across his email, bank, social media, and grocery store accounts. **Two out of four worked**: email and bank. The rest didn't.

That 2 out of 4 is the whole argument against password reuse: one breach becomes many. A password manager fixes the reuse, and MFA covers the rest. Even if the attacker (me) has your password, that second layer keeps them out.

From the defender's side, credential stuffing has a recognizable shape in the logs: a burst of failed logins across many accounts from one source, then a success.

*ATT&CK: Credential Stuffing (T1110.004), Gather Victim Identity Information (T1589)*

## Day 3 · Phishing triage

We learned how phishing is carried out and how to protect against it, especially social engineering, where attackers target humans instead of machines. Then I read through 11 emails to find the PHISH.

The one that almost got me wasn't the urgent "your account will be deleted" email. It was a calm, routine-looking sign-in alert from "TBFC IT Security": *new device, unknown location, review your recent sign-ins if this wasn't you.* It used the same reassuring tone real Google and Microsoft alerts use, which is exactly why it worked on me.

Hovering over the button was what saved me. It pointed to `wareville-secure-alerts.net`, a lookalike domain that puts the real name up front and adds "secure" and "alerts" to look official. The sender address used the same fake domain, so there were two chances to catch it.

![Phishing email posing as a TBFC IT Security sign-in alert](/images/advent-2026/day3-phish-hover.png)

My takeaway: phishes don't always sound urgent. Sometimes they're warm and friendly, and the most convincing phish doesn't look suspicious. It looks like a security control.

## Day 4 · /home Alone

This one covered the basics of the Linux command line. To set the scene: McSkidy just remembered her credentials for the machine (or should I say web server?), and nothing around her seemed familiar, so we started with basic commands to help her move around.

![ECTO1 login banner](/images/advent-2026/day4-ecto1-banner.png)

- `pwd` (print working directory) tells you exactly where in the file system you are.
- `ls` shows what else is here, and `ls -l` gives a more detailed view.

`ls` showed McSkidy's old notes file. But before reading it: who are we logged in as, and what machine is this?

- `whoami` tells you which user is logged in.
- `hostname` does the same job for the machine itself.
- `uptime -p` shows how long the machine has been running. The `-p` gives the plain-English version.

Finally, time to read the old note for clues. `cat <filename>` prints a file's contents, and `cat notes.txt` showed what McSkidy had been trying to remind herself of. Turns out this was her own project, started and then completely forgotten after last year's incident.

![pwd, ls, whoami, hostname, uptime, and McSkidy's notes](/images/advent-2026/day4-first-look.png)

Then a quick system check:

- `lsb_release -a` prints details about the Linux distribution installed.
- `free -h` shows memory usage, and `df -h` shows disk usage. The `-h` means human-readable, so sizes show up in KB, MB, and GB instead of raw blocks.
- `systemctl status <service>` shows whether a background service is running. `systemctl` can also restart or stop services.

A web server, still running? McSkidy switched to the web server folder to dig a bit more. `cd` lets you change directory, and with the commands from earlier I moved through the folders and read files until I found the flag:

```bash
mcskidy@ECTO1-WEB:~$ cd /var/www/
mcskidy@ECTO1-WEB:/var/www$ ls
ecto1  html
mcskidy@ECTO1-WEB:/var/www$ cd ecto1
mcskidy@ECTO1-WEB:/var/www/ecto1$ ls
call-ecto1.sh  index.html  quotes.txt
mcskidy@ECTO1-WEB:/var/www/ecto1$ cat call-ecto1.sh | less
```

![Navigating to /var/www/ecto1 and reading call-ecto1.sh](/images/advent-2026/day4-var-www.png)

Piping into `less` let me scroll through the script (`less call-ecto1.sh` on its own does the same). The flag was sitting in the `reply()` function, under the "Prio 1. Flag trigger" block: `THM{....}`

![call-ecto1.sh with the hardcoded flag redacted](/images/advent-2026/day4-script-flag.png)

As McSkidy put it: "Classic past-me, even putting secrets in scripts."

**Defender's view:**

- **402 days of uptime** isn't a brag. It usually means no reboots, so kernel patches were never applied.
- **The script is dual CLI/CGI**, so it's reachable from the web. Anyone who sends it a keyword like "christmas" gets the secret back: a hardcoded secret plus keyword matching, with no authentication.
- **Her own notes called it:** "leaving everything running before the holidays… TODO: add guardrails." Forgotten servers are an attacker's best friend.

## Day 5 · Open House (OSINT)

We got to explore the town's notice board: interesting facts about everything going on in town, and a grey cat that everyone seems to adore. But wait... the "Our Team" section. TMI? They posted the entire Wareville Gazette team with full names, roles, and email addresses. It may not seem like much, but that's a good starting point for any social engineering attempt, and it gave away their email format: `first.last@gazette.thm`.

![The Wareville Gazette's public Our Team page](/images/advent-2026/day5-team-page.png)

Time to check what they left around the back. The page I always jump to for any web testing: `robots.txt`. It listed a path they didn't want indexed, `/archive/`.

![robots.txt disallowing /archive/](/images/advent-2026/day5-robots.png)

I went straight to it, and it loaded. That's the thing about robots.txt: it never blocks anything. It only asks search engine crawlers not to index a path, and listing a path there points it out to attackers. It isn't access control.

![The contributor archive with byline handles](/images/advent-2026/day5-archive.png)

The archive had some fun information and what looked like usernames, but I wasn't sure. At the bottom was a document, "Annual Report 2025 (PDF)." Anything useful in there? I downloaded it and ran:

```bash
exiftool ~/Downloads/WarevilleGazetteAnnualReport2025.pdf
```

![exiftool output showing Author: jfrostwood](/images/advent-2026/day5-exiftool.png)

**Author: jfrostwood.** That confirmed my hunch that everything in the archive was a username, and it revealed their username format: first initial plus last name. Jamie Frostwood got outed!

Put it all together and an attacker has valid usernames, a reliable email list for phishing, and personal details ("keen sea swimmer, reluctant cyclist," "lives on the harbour road") that are ready-made password-guessing material from Day 2.

**Defender's view:** strip metadata before publishing documents, and don't list sensitive paths in robots.txt. Put them behind authentication instead.

## Day 6 · hLLM Alone

This day we dove into large language models and how they generate text, and then I got to use one myself.

McSkidy kept wondering about the email that emptied the town. From the previous days we know everyone in Wareville received a phishing email that tricked them into taking all of December off. The thing is, every email was perfectly personalized by name, role, and so on. No single attacker could type and send those in the time it took each person to receive one. That's where the LLM comes in, fed by exactly the kind of OSINT from Day 5.

We covered next-token prediction, and I appreciated the refresher. The model doesn't look anything up. It predicts the most likely next piece of text, one token at a time. That's why it can confidently hand you a phone number that doesn't exist, a policy nobody wrote, or a statistic from nowhere. That's hallucination, and it comes from how the technology works, not from a bug in one product. Fluent and confident does not mean accurate.

I started with ELF (Everyday Language Friend), which runs on the same transformer-based technology used to craft the phishing campaign. My warm-up was a simple out-of-office message for the Christmas period, and it went as smoothly as expected.

![ELF writing an out-of-office message and explaining next-token prediction](/images/advent-2026/day6-out-of-office.png)

Next was AIDE (AI Investigation and Detection Engine), McSkidy's AI assistant built into her SOC. I used it to analyze the phishing email, and it flagged a sender address mismatch: `warevile.thm`, missing an "e," against the real `wareville.thm`. That's typosquatting, the same lookalike-domain trick as Day 3's `wareville-secure-alerts.net`. It also called out the other red flags, like urgency and the too-good-to-be-true reward.

![AIDE identifying the typosquatted sender domain](/images/advent-2026/day6-typosquat.png)

To close it out, we used AIDE for security research on Wareville Harbour. The critical risk turned out to be the lighthouse sensor (DHT-058M): old, unmonitored, and with no authentication, even though boats depend on it to get home safely.

![AIDE ranking the harbour's critical services](/images/advent-2026/day6-critical-services.png)

I secured it by turning on authentication, setting an alarm on any config change, and setting a password, which gave me the flag: `THM{....}`

![Steps to secure the lighthouse sensor, flag redacted](/images/advent-2026/day6-lighthouse-fix.png)

**Defender's view:** AIDE caught the same thing I caught by hand on Day 3. But hallucination applies to AI analysts too. An AI tool in a SOC can sound just as confident when it's wrong, so its findings still need a human to verify them.

## Day 7 · Home (Page) Alone

We looked at the email that tricked everyone, but more importantly at the link inside it and how everyone fell for it. The email that emptied Wareville served a dual purpose: leave the town undefended with McSkidy home alone, and lure everyone into clicking `https://tbfc-holiday-2026.thm/confirm`. It's the same link from the "fully paid December off" email that AIDE flagged on Day 6.

We dove into how that page works, covering HTML, CSS, JavaScript, and DNS, and went through it three ways: the site, the code, and the request.

**The site.** The form asks for simple details at first, like name and department. Then it gets more intrusive: which systems and applications do you use daily? Then your current system password. Then what security tools your team uses.

![The TBFC Holiday Gift Portal phishing form](/images/advent-2026/day7-gift-portal.png)

That escalation is the point. Easing people in with harmless questions first is a classic social engineering technique, and the last two questions aren't just credential theft, they're reconnaissance. Knowing a team's systems and defenses tells an attacker what to target and what to avoid. Users should have stopped at the password field: no HR system asks for your password.

Also notice the padlock and `https://` in the address bar. HTTPS only means the connection is encrypted. Here, it encrypted Sarah's password all the way to the attacker. A padlock doesn't mean a site is legitimate.

**The code.** Because McSkidy captured the site before the GET Bandits shut it down, we could review its source. The form sends everything by POST to `/submit`, and the password field is a plain `type="password"` input.

![The phishing page's HTML, with the POST form and password field](/images/advent-2026/day7-form-code.png)

**The request.** DNS resolved `tbfc-holiday-2026.thm` to `10.10.87.42`. The request headers show what the victim's browser sends, like `GET /confirm`, the Host, and the User-Agent (`Mozilla/5.0`). The response came back `200 OK` and set a session cookie.

![DNS lookup, HTTP request, and HTTP response for the phishing page](/images/advent-2026/day7-dns-request.png)

I entered a random string as the password to see what would happen when I submitted. Just like that, everything in the form went straight to the attacker's server in one POST request.

![The outgoing POST to /submit carrying the form data](/images/advent-2026/day7-post-submit.png)

**Defender's view:** The domain `tbfc-holiday-2026.thm` and the IP `10.10.87.42` become indicators of compromise to block. Then check proxy and DNS logs for who visited the domain, and especially who sent a POST to `/submit`. Those users need their passwords reset.
