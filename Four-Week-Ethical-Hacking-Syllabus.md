# Four-Week Ethical Hacking Syllabus

**Audience:** A professional DevOps engineer transitioning to security, and a complete beginner to computing.  
**Main playground:** TryHackMe.  
**Working assumption:** 18 hours per person per week: six 3-hour sessions, with one rest or catch-up day. Adjust after your first week.  
**Outcome:** A strong beginner foundation, introductory web and network testing experience, and a small portfolio of lab reports. The DevOps learner may reach early-intermediate understanding in familiar infrastructure topics; four weeks cannot guarantee intermediate penetration-testing proficiency, especially for a complete computing beginner.

---

## 1. What needs improving in the original plan

1. **Timeline:** The original phases cover 12 weeks, not four. The plan below prioritizes fundamentals, web security, a guided assessment, and reporting; cloud and containers are extensions, not a separate deep-dive phase.
2. **The starting gap:** A beginner needs files, applications, operating systems, browsers, and terminal basics before enumeration or exploitation. Both learners have different starting points, so they need separate outcomes.
3. **Scope and safety:** Ethical hacking requires explicit authorization, defined targets, and agreed rules. A publicly accessible system is not automatically an authorized target.
4. **Application basics:** HTTP requests, browsers, sessions, databases, and authentication must come before SQL injection and access-control labs.
5. **Depth versus video overload:** Watching several multi-hour videos in addition to labs exceeds the available time. Watch the relevant chapters, then practice. Full-length courses are optional reference material.
6. **Professional workflow:** Scoping, evidence, reproducibility, severity, remediation, reporting, and retesting are as important as finding a flag.
7. **Assessment:** The original plan has no concrete weekly checks or catch-up route. This syllabus includes both.
8. **Availability:** TryHackMe room names, paths, subscription requirements, and time limits change. The TryHackMe path pages returned a rate-limit response during preparation, so individual room availability and pricing were **not independently verified**. Use the in-platform search and substitute the equivalent topic if a room is unavailable. The TryHackMe homepage currently lists Cyber Security 101 and Jr Penetration Tester.
9. **Walkthroughs:** Video walkthroughs can spoil labs and make progress look stronger than actual understanding. Try independently first, then use a hint, then a targeted walkthrough only if needed.
10. **Realistic outcomes:** A guided lab is not a production penetration test, and a course completion is not proof of job readiness.

## 2. Ground rules and setup

### Authorization and safety

- Perform active scanning, login testing, exploitation, and privilege-escalation exercises **only** on the explicitly assigned TryHackMe machine or a lab that expressly permits the exercise, such as a PortSwigger Academy instance. Stay within that lab's rules and target scope.
- Do not scan home, workplace, cloud, public, or third-party systems just because you can reach them. Work systems require written authorization and a defined scope. Do not use real passwords, customer data, or sensitive company material in lab notes.
- Do not practice phishing, denial-of-service, persistence, or malware deployment as part of this syllabus. Do not copy lab techniques into production.
- Record lab names and non-sensitive evidence. Keep credentials, tokens, VPN configuration files, and personal details out of shared notes and screenshots.

### Before Day 1

1. Each person creates their own TryHackMe account and a separate notebook. Confirm access to the introductory learning material and a browser-based AttackBox if available. A free account may have restrictions; check current pricing and limits yourself before paying.
2. Use a current browser and a password manager; enable MFA where available. Do not share accounts.
3. Decide on a quiet study time, a place for notes, and how to ask for help. On one computer, take turns as driver; ideally use separate devices and lab instances.
4. Start with the TryHackMe browser environment rather than installing Kali or changing your normal computer. If the browser environment is unavailable, use TryHackMe's current connection instructions. Do not expose a vulnerable VM to the internet; be especially careful about network settings if you later use local labs.
5. The DevOps learner should not use company accounts, credentials, repositories, or production infrastructure for exercises.

### Daily routine: 180 minutes

| Time | Activity |
|---|---|
| 10 min | Recall yesterday's concepts without notes and agree on the day's target. |
| 35 min | Watch the assigned video chapter or read the assigned source. Pause and explain it. |
| 90 min | Guided lab: beginner drives first; then swap. Each person performs the important steps. |
| 25 min | Separate track: beginner repeats the basics; DevOps learner investigates the listed deeper question. |
| 20 min | Write evidence, fixes, and a short teach-back. |

Breaks are included in these blocks as needed. The 25-minute extension is **inside**, not in addition to, the three hours. Longer videos are chapter libraries; do not watch them in full on top of the schedule.

**When stuck:** Try for 15 minutes; reread the task and error; check official documentation; use one hint; then use a walkthrough only for the blocked step. Record what you learned, and redo the step without the walkthrough. If one person is stuck on a prerequisite, they repeat that day's fundamentals rather than being pulled into a harder lab.

### Track labels

- **Together:** Shared concept and authorized lab.
- **Beginner:** The brother's minimum independent outcome.
- **DevOps:** A deeper analysis or infrastructure connection for the professional learner.
- **Evidence:** What each person saves or explains before moving on.

---

## 3. Video and reference library

Video titles and publishers below were checked through YouTube's public metadata on 10 December 2026. Playback, captions, chapter markers, regional access, and instructional quality were not independently verified. Pick the stated topic in the video's chapters or transcript; if unavailable, use the linked written source. Older demonstrations may use different software versions.

### Core video chapters

| ID | Video | Use in this course |
|---|---|---|
| V1 | [How to use TryHackMe for beginners](https://www.youtube.com/watch?v=AN5IMdfUKSU) — Essa's Cyber Cafe | Day 1: account, room, and AttackBox orientation; prefer current TryHackMe instructions if the UI differs. |
| V2 | [Introduction to Linux – Full Course for Beginners](https://www.youtube.com/watch?v=sWbUDq4S6Y8) — freeCodeCamp.org | Week 1: terminal, navigation, files, users, permissions. Select relevant chapters only. |
| V3 | [Computer Networking Course – Network Engineering](https://www.youtube.com/watch?v=qiQR5rTSshw) — freeCodeCamp.org | Weeks 1–2: IP, DNS, ports, TCP/UDP, routing; this is a long course, not a required full viewing. |
| V4 | [Networking Basics](https://www.youtube.com/watch?v=_IOZ8_cPgu8) — IT k Funde | Week 1: approachable introduction to routers, switches, gateways, and firewalls. |
| V5 | [Hands-On Cybersecurity and Ethical Hacking – Full Course](https://www.youtube.com/watch?v=ug8W0sFiVJo) — freeCodeCamp.org | Weeks 2–4: choose sections matching reconnaissance, scanning, or web testing. Lab instructions and official docs take precedence. |
| V6 | [Learn Python – Full Course for Beginners](https://www.youtube.com/watch?v=rfscVS0vtbw) — freeCodeCamp.org | Week 2: select basic variables, strings, conditionals, and file reading; no need to finish the full course. |
| V7 | [Kubernetes Security Best Practices](https://www.youtube.com/watch?v=oBf5lrmquYI) — TechWorld with Nana | Week 4 DevOps extension: only the relevant RBAC, network, or workload-hardening section. |
| V8 | [How to Learn Ethical Hacking](https://www.youtube.com/watch?v=Y9ncnSV7onM) — TryHackMe | Optional Day 1 orientation or catch-up: learning habits, not a substitute for lab work. |

**Optional deeper sources after the four weeks:** [Network penetration testing for beginners](https://www.youtube.com/watch?v=3Kq1MIfTWCE) — freeCodeCamp.org; published as a 2019 course, so expect older tools and demonstrations. [Container Security Explained End to End](https://www.youtube.com/watch?v=mBiUKUycvts) — Cloud Advocate. Use both as topic references, not unreviewed production guidance.

### Non-video references and labs

- [TryHackMe](https://tryhackme.com/) — primary practice platform; search its current learning paths for **Pre Security** and **Cyber Security 101**. If Pre Security is renamed or unavailable, use the equivalent beginner computing, networking, Linux, and web lessons.
- [MDN: How the web works](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works) — browser, server, DNS, HTTP.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — free written lessons and intentionally vulnerable interactive web labs. Its page says the free Burp Suite Community Edition can be used to experiment.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — awareness framework for web-application security risks; the project identifies the 2025 edition as current.
- [Nmap reference guide](https://nmap.org/book/man.html) — understand scan options and output; only scan an explicitly assigned lab target.
- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) — optional beginner command-line practice on the game's designated servers and under its rules.
- [CyLab Security Academy](https://cylabacademy.org/) — optional beginner challenges from the platform formerly known as picoCTF.

---

## 4. Week 1 — Computing, Linux, networking, and the web

**Goal:** Build a mental model of computers, files, commands, networks, and basic HTTP. The beginner must drive; the DevOps learner should practice explaining without jargon.

### Day 1 — Computers and ethical boundaries
- **Watch/read:** V1, then TryHackMe's own getting-started instructions.
- **Together:** Identify browser, website, operating system, application, file, folder, and terminal. Sign in individually, find the learning paths, launch a permitted introductory lab, and identify its assigned target and instructions.
- **Beginner:** Create a folder for study notes; explain the difference between a browser, a website, and an operating system.
- **DevOps:** Write a simple lab rules-of-engagement note: target, permission, allowed actions, and stop conditions.
- **Evidence:** One diagram of your computer, browser, training platform, and lab target; one sentence explaining why permission matters.

### Day 2 — Terminal and files
- **Watch:** V2, chapters on the shell and navigating files.
- **Together:** In the lab environment, practice `pwd`, `ls`, `cd`, `mkdir`, `cat`, and `man`; create a practice file using the lab instructions. Explain absolute versus relative paths. Avoid deleting anything outside your practice directory.
- **Beginner:** Navigate to the practice folder and read a file without copying a walkthrough.
- **DevOps:** Explain shell versus operating system and show how command arguments change behavior.
- **Evidence:** A short command journal describing three commands in plain English.

### Day 3 — Linux users and permissions
- **Watch:** V2, users, groups, and file permissions.
- **Together:** Complete the relevant TryHackMe Linux fundamentals material. Examine `whoami`, `id`, and `ls -l` in the lab. Explain read, write, and execute; distinguish a regular user from an administrator.
- **Beginner:** Explain who can read a sample file and what a permission error means.
- **DevOps:** Relate least privilege and privilege escalation to identity, file ownership, and process access; avoid production examples containing secrets.
- **Evidence:** A small permissions table and one least-privilege recommendation.

### Day 4 — Networking fundamentals
- **Watch:** V4 or V3 chapters covering devices, IP addresses, ports, and TCP/UDP.
- **Together:** Complete the introductory networking lesson. Draw a client, router, DNS resolver, and server; label IP address, port, and direction of a request.
- **Beginner:** Explain IP address versus port and why DNS is useful.
- **DevOps:** Explain a subnet, route, firewall, and why an open port alone does not establish a vulnerability.
- **Evidence:** The labeled diagram and two examples of TCP-based services.

### Day 5 — The web and HTTP
- **Read/watch:** [MDN: How the web works](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works), plus a relevant V3 chapter.
- **Together:** Use TryHackMe's web/HTTP fundamentals content. In browser developer tools on a permitted training page, find a request method, URL, status code, and response. Explain HTTP versus HTTPS, and what cookies are used for.
- **Beginner:** Describe the request–response cycle and distinguish `200`, `403`, and `404` at a high level.
- **DevOps:** Explain TLS's purpose and the difference between authentication and authorization.
- **Evidence:** A redacted example request/response diagram; never copy live cookies or tokens.

### Day 6 — Consolidation and assessment
- **Read/watch:** Revisit the weakest chapter from V2, V3, or MDN.
- **Together:** Repeat a beginner Linux exercise without a walkthrough; explain a browser-to-server request from memory.
- **Beginner:** Independently locate and read a lab file, explain a permission, and describe DNS, IP, and port.
- **DevOps:** Teach the same concepts and add one defensive control for each.
- **Evidence:** Each learner writes a one-page summary; mark gaps for catch-up.

**Week 1 gate:** Proceed if the beginner can navigate the lab, identify a file and directory, explain IP versus port, and describe a simple HTTP exchange. If not, spend the next study day repeating Days 2–5; keep the calendar flexible rather than skipping prerequisites. Day 7 is rest or catch-up.

---

## 5. Week 2 — The security workflow and controlled enumeration

**Goal:** Understand authorized assessment workflow, read scan results, inspect web traffic, and build basic scripting literacy.

### Day 8 — Threats, risk, and methodology
- **Watch/read:** V5 section on security basics or the introductory TryHackMe security lesson.
- **Together:** Define asset, threat, vulnerability, impact, likelihood, and mitigation. Outline scope → enumeration → hypothesis → safe validation → evidence → remediation → retest.
- **Beginner:** Explain the difference between a weakness and a real-world impact.
- **DevOps:** Map one familiar deployment to trust boundaries and likely attack surfaces without using company-specific data.
- **Evidence:** A one-page threat model of a fictional web app.

### Day 9 — Scanning versus enumeration
- **Watch/read:** V5 on scanning, plus the [Nmap guide](https://nmap.org/book/man.html).
- **Together:** Complete a guided TryHackMe Nmap/scanning lesson against its assigned target. Follow the room's exact scope and instructions; note host, port, service, and observed output. Do not scan a range unless the room explicitly permits it.
- **Beginner:** Explain open versus closed/filtered as reported by a scanner, and distinguish a port from a service.
- **DevOps:** Explain why scan results and version detection are observations, not proof of compromise.
- **Evidence:** A small service inventory and an uncertainty note.

### Day 10 — Service enumeration and hypotheses
- **Watch/read:** V5 section on service discovery; revisit V3 on ports if needed.
- **Together:** Continue a guided TryHackMe enumeration task. For each visible service, note a question, how the room permits checking it, and the observation.
- **Beginner:** Select one service and explain what it appears to do.
- **DevOps:** Propose a hardening measure and a false-positive explanation for one observation.
- **Evidence:** Three rows: observation → hypothesis → permitted next check.

### Day 11 — HTTP inspection and a proxy
- **Read:** [PortSwigger Web Security Academy](https://portswigger.net/web-security) and the platform's introductory proxy material.
- **Together:** In a permitted training lab, inspect a request and response with browser tools or Burp Community if available. Identify method, path, headers, body, response status, and session handling. Use only a lab account and lab data.
- **Beginner:** Explain what changes when submitting a form.
- **DevOps:** Trace the request across browser, proxy, app, and backend trust boundaries.
- **Evidence:** A sanitized request diagram and one hypothesis about an input.

### Day 12 — Windows and permissions
- **Watch/read:** Use a TryHackMe Windows fundamentals lesson; if unavailable, use the equivalent current beginner module.
- **Together:** Identify users, groups, files, permissions, processes, and administrator versus standard user; compare these concepts with Linux.
- **Beginner:** Explain why normal users and administrators should not have identical permissions.
- **DevOps:** Compare Windows and Linux identity/privilege boundaries and suggest one least-privilege control.
- **Evidence:** A Linux-versus-Windows comparison with three concepts.

### Day 13 — Basic scripting and review
- **Watch:** V6 chapters on variables, strings, conditionals, and reading a file.
- **Together:** Read a small local practice text file and count or print selected lines using Python, or follow an equivalent beginner scripting lesson. Use synthetic data only; do not write a scanner or credential tool.
- **Beginner:** Explain what a variable, condition, and error message mean.
- **DevOps:** Explain input validation and how to avoid logging secrets in scripts.
- **Evidence:** A short script or pseudocode plus a plain-language description.

**Week 2 gate:** Each person can explain authorization, interpret a basic lab service inventory, distinguish a hypothesis from evidence, and identify parts of an HTTP request. Repeat Days 9–11 if not. Day 14 is rest or catch-up.

---

## 6. Week 3 — Web vulnerabilities and defensive fixes

**Goal:** Understand and safely validate representative web security weaknesses, not memorize payloads. Complete only lab exercises on the platform's intended targets.

### Day 15 — Web app structure and the OWASP model
- **Read:** [OWASP Top 10](https://owasp.org/www-project-top-ten/) and MDN's web overview.
- **Together:** Diagram browser, frontend, API, database, identities, and trust boundaries. Distinguish client-side input validation from server-side enforcement.
- **Beginner:** Explain what a database and an API do at a high level.
- **DevOps:** List one detection and one prevention control for a fictional app.
- **Evidence:** An annotated app diagram with at least two trust boundaries.

### Day 16 — Authentication, sessions, and access control
- **Read/lab:** [PortSwigger access control](https://portswigger.net/web-security/access-control); complete one apprentice-level access-control lab or the equivalent TryHackMe lesson.
- **Together:** Use only the accounts and data provided by the lab. Contrast proving identity with checking permissions; discuss insecure direct object references (IDOR).
- **Beginner:** Explain why changing an identifier must not grant access to someone else's data.
- **DevOps:** Design server-side authorization checks and an audit event; do not rely on hiding UI elements.
- **Evidence:** Lab observation, security impact, and a control to retest.

### Day 17 — SQL injection fundamentals
- **Read/lab:** [PortSwigger SQL injection](https://portswigger.net/web-security/sql-injection); attempt one apprentice-level lab.
- **Together:** Understand how untrusted input can affect a database query, using only the lab's intended data and instructions.
- **Beginner:** Explain the relationship between a web form, app, and database.
- **DevOps:** Explain parameterized queries, least-privileged database access, and how to confirm a fix.
- **Evidence:** A diagram of the unsafe data flow and the proposed safe flow.

### Day 18 — Cross-site scripting fundamentals
- **Read/lab:** [PortSwigger cross-site scripting](https://portswigger.net/web-security/cross-site-scripting); attempt one apprentice-level reflected-XSS lab.
- **Together:** Trace untrusted input from application response to browser. Use only the lab's stated proof of concept.
- **Beginner:** Explain why executing unexpected script in a browser is different from displaying text.
- **DevOps:** Describe context-aware output encoding and content security policy as a defense-in-depth measure, not a replacement for encoding.
- **Evidence:** An input → response → browser diagram and one mitigation.

### Day 19 — Session security and defensive review
- **Read/lab:** Choose a beginner authentication or session-related lesson from TryHackMe or PortSwigger. If time is tight, repeat Day 16 instead.
- **Together:** Explain session lifetime, logout, and secure handling of credentials. Test only the lab-provided workflow and accounts.
- **Beginner:** Explain why a session must be protected after login.
- **DevOps:** Review how logs, rate limits, secure cookie attributes, and MFA can reduce risk; identify which control addresses which threat.
- **Evidence:** One short finding with observation, impact, and remediation.

### Day 20 — Mini assessment
- **Together:** Choose one previously unseen beginner web lab. Agree scope, explore, form a hypothesis, validate per lab rules, document what happened, and recommend a fix. Use hints only after independent effort.
- **Beginner:** Explain the request, the observation, and the likely root cause.
- **DevOps:** Write a reproducible but lab-scoped finding and a remediation/retest plan.
- **Evidence:** Each person independently writes a finding using the template below.

**Week 3 gate:** Explain authentication versus authorization, one SQL injection mechanism, and one XSS mechanism; independently document at least one lab finding and a plausible fix. If a lab is too hard, repeat its introduction and choose an easier lab. Day 21 is rest or catch-up.

---

## 7. Week 4 — Guided assessment, reporting, and DevOps security

**Goal:** Bring the workflow together and practice clear communication. The DevOps learner adds infrastructure analysis while the beginner reinforces foundational skills.

### Day 22 — Privilege boundaries and misconfiguration
- **Watch/read:** Relevant V5 security section; choose a guided TryHackMe Linux permissions or privilege-escalation introduction.
- **Together:** In the assigned lab, investigate the misconfiguration identified by the lesson. Explain the boundary between a standard user and a privileged user; follow only lab instructions.
- **Beginner:** Explain why an overly broad permission creates risk.
- **DevOps:** Identify the underlying configuration problem and least-privilege remediation; explain how to verify it.
- **Evidence:** Boundary diagram, lab observation, and fix. Do not attempt persistence.

### Day 23 — Cloud, CI, and containers through a security lens
- **Watch:** V7 relevant chapters, or the container video in the optional library.
- **Together:** Draw a fictional pipeline: repository → build → container image → deployment. Identify identities, secrets, and trust boundaries without adding real credentials.
- **Beginner:** Explain what a container and a deployment pipeline are in plain language.
- **DevOps:** Choose two failure modes, such as overbroad permissions and an untrusted image; map each to prevention, detection, and a retest. Use concepts only, not a production environment.
- **Evidence:** One fictional architecture diagram and a two-row control table.

### Day 24 — Plan your capstone
- **Read:** Review your notes, the room's rules, and the lab report template.
- **Together:** Select one beginner guided TryHackMe machine or web lab, preferably one neither person has completed. Confirm that each learner can access it; explicitly write allowed target, time limit, and stop conditions. Use a web lab from PortSwigger if the TryHackMe option is unavailable.
- **Beginner:** Identify the target, explain what is in scope, and propose the first safe observation.
- **DevOps:** Prepare an evidence checklist and prioritize observations versus assumptions.
- **Evidence:** Written mini-scope and test plan. No walkthrough yet.

### Day 25 — Capstone: investigate
- **Together:** Work only against the assigned lab target. Enumerate as permitted, document observations, and test one reasonable hypothesis. Switch driver halfway through.
- **Beginner:** Perform at least one observation independently and explain the result.
- **DevOps:** Record assumptions, alternatives, and the likely trust boundary.
- **Evidence:** Timestamped non-sensitive notes and sanitized observations. If blocked after the standard hint process, continue with the guided route.

### Day 26 — Capstone: validate and remediate
- **Together:** Complete the lab's guided validation if possible, without leaving scope. Identify the root cause and a proportionate fix; describe how you would verify the fix. Do not modify shared infrastructure.
- **Beginner:** Explain what you observed rather than claiming success you did not see.
- **DevOps:** Describe prevention, detection, and verification; distinguish a recommended fix from one actually implemented.
- **Evidence:** One draft finding; state clearly if validation or remediation was not performed.

### Day 27 — Report, teach back, and next plan
- **Together:** Each person independently writes a one-page report, then reviews the other's for clarity. Give a five-minute teach-back without reading the report.
- **Beginner:** Explain the target, one observation, one risk, and one fix in plain language.
- **DevOps:** Add severity rationale, limitations, and a concrete retest plan; avoid inflated impact claims.
- **Evidence:** Two reports, individual skill checklists, and a 4–8 week next-step plan.

**Week 4 gate:** Each learner can work within a documented lab scope, explain their evidence and uncertainty, describe at least one root cause and fix, and communicate a retest plan. Successful lab completion is useful, but evidence and understanding matter more than a flag. Day 28 is rest or catch-up.

---

## 8. Lab journal and finding template

Use this after every lab. Do not include passwords, tokens, real personal data, or screenshots containing them.

```text
Date and learner:
Platform / room:
Authorized target and scope:
Goal:
What I observed:
My hypothesis and alternatives:
What I did within the lab's rules:
Result and evidence (redacted):
Root cause or uncertainty:
Potential impact (only what evidence supports):
Recommended fix:
How I would retest:
Was the fix actually implemented and retested?:
What I would study next:
```

For the capstone, add a short executive summary, scope and limitations, reproducible lab-only steps, and a severity rationale. If the lab was guided, say so. If a vulnerability was inferred rather than validated, say so.

## 9. Final skills checklist

Each learner marks **independent**, **with help**, or **not yet**:

- [ ] Explain explicit authorization and point out the exact lab scope.
- [ ] Navigate directories, inspect files, and explain basic Linux permissions.
- [ ] Explain IP, DNS, ports, TCP versus UDP, and what a firewall does.
- [ ] Describe HTTP request/response, cookies, authentication, and authorization.
- [ ] Read a basic authorized Nmap lab result without assuming every open port is exploitable.
- [ ] Describe the causes and one defense each for broken access control, SQL injection, and XSS.
- [ ] Explain user versus administrator privilege and least privilege.
- [ ] Write an evidence-based lab finding, remediation, and retest plan.
- [ ] Recognize uncertainty, ask for a hint appropriately, and avoid overstating results.

**Beginner success:** Complete most items with help or independently, and confidently use a training environment.  
**DevOps success:** Complete the same fundamentals independently and explain how identity, network boundaries, containers, and pipelines affect risk. Neither result alone qualifies someone to conduct an unsupervised production penetration test.

## 10. After the four weeks

1. Spend another 4–8 weeks completing missing fundamentals and beginner guided rooms. Move to the current Jr Penetration Tester path only when the foundations feel comfortable and check its current prerequisites and pricing.
2. Continue PortSwigger's apprentice labs, then progress gradually. Keep practicing reproducible reports and remediation.
3. DevOps learner: deepen cloud identity, container/Kubernetes isolation, CI/CD security, and threat modeling using authorized training environments. Beginner: continue networking, Linux, Python, Windows, and basic web development before specializing.
4. Build a small portfolio of **sanitized lab-only** reports. Seek feedback from a qualified practitioner. Consider a formal course or certification only after checking current requirements, cost, and relevance to your intended role.

---

**How to start today:** Open Day 1, create individual accounts, watch the relevant part of V1, launch an introductory permitted lab, and write the target and permission in your notebooks. At the end of the session, record the actual time it took so the schedule can be adjusted.
