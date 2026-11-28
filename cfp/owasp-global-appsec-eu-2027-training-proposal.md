# Training proposal: Traps in Your App

Two-day class, for the OWASP Global AppSec EU 2027 Call for Trainers (Vienna, training days
21-23 June 2027). Call closes 10 December 2026. Submission is through Sessionize; the form fields are behind the login,
so the sections below follow what the call says reviewers judge (abstract, detailed outline with timing
and learning objectives per module, hands-on content, trainer expertise). Copy each block into the
matching field.

Items marked **[TODO]** need a fact only you have. Do not submit with them in place: accepted abstracts
and bios are published exactly as submitted.

---

## Title

**Traps in Your App: Hands-on Deception Engineering for the OWASP Top 10**

Alternatives:
- Traps in Your App: Building Detection Points Attackers Cannot Avoid
- Traps in Your App: In-Application Deception from First Decoy to Production

## Format

| Field | Value |
|---|---|
| Length | 2 days |
| Level | Intermediate |
| Delivery | In person, hands-on (about 65% lab time) |
| Class size | Up to 24 students **[TODO: confirm the cap you are comfortable with]** |
| Language | English |

## Short description (program listing)

Your application knows exactly what a valid request looks like, yet it stays silent while it is being
enumerated, injected and logged into with stolen credentials. In this two-day lab you will write decoy
routes, canary rows, decoy accounts and honeytokens into a real web application, attack it, and leave
with detections that have no innocent explanation.

## Abstract

We have never had so many logs, and we have never detected so late. A 401 on the login page may be a
brute-force attempt or someone back from holiday. A 403 on an admin API may be privilege escalation or
a frontend asking for too much. Every one of those events needs a human to decide what it means, and a
rule that fires two hundred times a day ends up muted. Nobody has to evade a detection that is already
buried.

This training is about the one kind of event that needs no interpretation: a touch on something that
nothing legitimate ever references. No screen links to it, no client requests it, no test hits it. The
only way to reach it is to go looking, and looking is intent.

Over two days, students build that kind of detection directly into application code. We work through
four layers where an application can lie: routing (ghost routes, decoy object IDs, debug headers),
data (canary rows and decoy tables), identity (decoy accounts and seeded credentials) and the artifacts
around the code (repositories, CI variables, wikis, storage). Each technique is mapped to the OWASP
Top 10:2025 category it exposes and to the honey trap detection points of OWASP AppSensor, and each one
is written, attacked and verified in the lab.

Building the trap is the easy half. The second day is about keeping it alive in production: making a
decoy indistinguishable from the real application under response and timing analysis, shipping a signal
without ever breaking a request, keeping QA, DAST and your own pentesters from paging the on-call team
without opening a blind spot, testing in CI that the signal still fires, and deciding in advance whether
you cut the attacker off or watch. We also cover the hard limits: never a real vulnerability as bait,
never production data, never plaintext credentials in your own logs, never striking back.

The class closes with a red versus blue capstone. Each team instruments an application it has not seen
before, then attacks another team's. Scoring rewards detections with zero false positives and attacker
goals reached without being seen.

Everything in the class is built with plain framework code and open source tools. No commercial product
is used or required, and the complete lab environment is handed to students to reuse at work.

## Who should attend

- Developers and tech leads who own a web application or API and want detection they can write and
  maintain themselves.
- Application security engineers and security champions who need high-confidence signals from inside
  the application, not another source of alerts to tune.
- Detection engineers, SOC analysts and incident responders who consume application events and want
  them to arrive with severity and context already attached.
- Penetration testers and red teamers who want to understand, and learn to spot, in-application
  deception.

## Prerequisites

- Able to read and make small changes to a web application in Python or JavaScript. Every lab ships in
  both a Flask and an Express version; students pick one.
- Working knowledge of HTTP, sessions and SQL.
- Familiarity with the OWASP Top 10 at awareness level. No previous deception or honeypot experience is
  needed.

## What students need to bring

- A laptop with administrator rights, 8 GB of RAM or more and 20 GB of free disk.
- Docker Desktop or Docker Engine with Compose, installed and tested before class.
- A code editor and a modern browser.
- No licenses, cloud accounts or paid tools. The lab runs fully offline once the images are pulled; a
  pre-class checklist and image list are sent one week ahead.

## What students take home

- The complete lab: a multi-tenant invoicing application in Flask and Express, the attacker scripts,
  and the signal pipeline, as a Docker Compose project.
- A catalog of detection points mapped to OWASP Top 10:2025 and to OWASP AppSensor HT1, HT2 and HT3,
  with a reference implementation for each.
- A signal schema, an inventory-as-code template with an owner per decoy, and a CI test that fails when
  a decoy stops reporting.
- A one-page response playbook template and the metrics to report (false-positive rate, time to first
  touch, detection time against existing controls).
- Slides and lab guides.

## Learning objectives

By the end of the class, students will be able to:

1. Explain why interaction-based detection produces signals that signatures and heuristics cannot, and
   where it does not replace them.
2. Design decoys that are credible in their own application, unreachable by accident and harmless when
   touched.
3. Implement detection points in the routing, data, identity and artifact layers of a web application.
4. Map each detection point to the OWASP Top 10:2025 category it exposes and to AppSensor honey trap
   detection points.
5. Make a decoy indistinguishable from real behaviour in body, headers and timing, and test that claim.
6. Emit signals that carry subject, source and sequence, without logging secrets or personal data and
   without affecting the request path.
7. Operate decoys in production: inventory, ownership, CI verification, exclusion of expected sources,
   metrics and a response decision made before the incident.
8. Recognise the legal and safety limits of in-application deception.

## Detailed outline

Class hours are 09:00 to 17:00 on both days, with one hour for lunch and two 15-minute breaks. That
leaves 12 hours 45 minutes of class time, of which about 8 hours 15 minutes is lab work.

**Schedule, day 1: Build the traps**

| Time | Module | Lab |
|---|---|---|
| 09:00 - 09:30 | 0. Lab setup and a first attack | Attack the unprotected app, look for it in the logs |
| 09:30 - 10:15 | 1. Signal versus noise | Classify twelve events |
| 10:15 - 10:30 | Break | |
| 10:30 - 12:00 | 2. Routing layer (A01, A02) | Lab 1 ghost routes, Lab 2 decoy IDs |
| 12:00 - 13:00 | Lunch | |
| 13:00 - 14:30 | 3. Data layer (A05) | Lab 3 canary row and output guard |
| 14:30 - 14:45 | Break | |
| 14:45 - 16:00 | 4. Identity layer (A07) | Lab 4 seeded credentials |
| 16:00 - 16:45 | 5. Fingerprint your own traps | Lab 5 swap and spot the decoys |
| 16:45 - 17:00 | Day 1 review and questions | |

**Schedule, day 2: Make them survive production**

| Time | Module | Lab |
|---|---|---|
| 09:00 - 10:15 | 6. Artifacts and honeytokens (A03, A04, A08) | Lab 6 CI token and canary key |
| 10:15 - 10:30 | Break | |
| 10:30 - 11:30 | 7. From abuse case to sensor (A06, A10) | Lab 7 three abuse cases, three sensors |
| 11:30 - 12:45 | 8. The signal pipeline (A09) | Lab 8 ship signals, one alert rule |
| 12:45 - 13:45 | Lunch | |
| 13:45 - 14:30 | 9. Operating without hurting yourself | Lab 9 CI test and playbook |
| 14:30 - 14:45 | Break | |
| 14:45 - 16:30 | 10. Capstone: red versus blue | Team exercise |
| 16:30 - 17:00 | 11. Your first week back | |

Module details follow. The time against each module matches the schedule above.

### Day 1: Build the traps

**Module 0. Lab setup and a first attack (30 min)**
- Start the lab. Run the provided attack against the unprotected application: route discovery, IDOR
  enumeration, SQL injection, credential reuse.
- Exercise: find the attack in the application and proxy logs. Most students cannot do it in the time
  given, which is the point.
- Objective: experience the detection gap the class sets out to close.

**Module 1. Signal versus noise (45 min)**
- What a log says ("this happened"), what a WAF says ("this looks like"), and what is missing ("this is
  an attack").
- Vocabulary: decoy, breadcrumb, honeytoken, signal. The three rules of a good decoy.
- Signature versus interaction: coverage, evasion, false positives, cost to operate.
- Prior art: OWASP AppSensor detection points and its honey trap category; MITRE Engage.
- Exercise: classify twelve events from the lab application as ambiguous or unambiguous, and justify it.
- Objective: tell an event that needs triage from one that does not.

**Module 2. Routing layer: Broken Access Control and Misconfiguration, A01 and A02 (90 min)**
- Ghost routes, decoy object IDs inside the range an attacker will iterate, debug headers, roles that
  do not exist.
- Why specificity raises severity, and why generic bait such as a CMS login path is a filter, not an
  alert.
- Lab 1: write ghost-route middleware that lets the application's real 404 answer. Prove it by diffing
  body, headers and response time against a genuine 404.
- Lab 2: plant decoy invoice IDs in an endpoint with an IDOR flaw. Return a fabricated record with the
  shape of a real one instead of a 403, and capture the enumeration sequence in the signal.
- Objective: detect exploration and enumeration by an authenticated user with a valid session.

**Module 3. Data layer: Injection, A05 (90 min)**
- Canary rows, decoy columns and backup-looking tables. Rows no legitimate query can return because of
  tenant scoping.
- The sensor belongs on the output, not the input: from "does this look like an attack" to "did
  something leave that could not leave".
- Lab 3: plant a canary row, add an output guard to the serializer, exploit the SQL injection and watch
  the signal. Then remove a tenant filter in the ORM and see the same signal fire, which turns the
  canary into an isolation test that runs in production.
- Objective: detect a successful injection or a tenant isolation failure regardless of the payload.

**Module 4. Identity layer: Authentication Failures, A07 (75 min)**
- Decoy accounts with a legitimate use rate of zero. One credential variant per place it is planted
  (repository, wiki, old ticket, CI variable, backup table), so the signal says where the leak was.
- The login hook: checked before the database, answered exactly like a failed login, password recorded
  only as a keyed hash.
- Lab 4: seed three credential variants, run the attacker script, and name the leaked source from the
  signal alone.
- Objective: detect credential theft and identify its origin without an investigation.

**Module 5. Fingerprint your own traps (45 min)**
- How an attacker tells a decoy from the real thing: response differences, timing, naming, error style,
  data that does not look lived in.
- Lab 5: pairs swap applications and try to pick out each other's decoys. Fix whatever was found.
- Objective: evaluate and harden a decoy against detection.

### Day 2: Make them survive production

**Module 6. Artifacts and honeytokens that travel: A03, A04 and A08 (75 min)**
- Marked tokens in CI variables, a decoy internal package name, honeytoken keys and certificates,
  canary files and decoy webhooks. Detection that still works after the data has left the building.
- Lab 6: seed a marked CI token and a canary API key with Canarytokens, then trigger them from the
  attacker container and trace the alert back to the place each was planted.
- Objective: detect compromise of the pipeline and the supply chain around the application.

**Module 7. From abuse case to sensor: Insecure Design and Exceptional Conditions, A06 and A10 (60 min)**
- Every abuse case in a threat model can carry a sensor. Fabricated errors that only fuzzing can reach.
- Lab 7: take three abuse cases from the lab application's threat model and write one detection point
  for each.
- Objective: derive detection points systematically from a threat model, not from a list of tricks.

**Module 8. The signal pipeline: Logging and Alerting Failures, A09 (75 min)**
- Event schema: severity set at the source, subject, source address, client, sequence, the decoy and
  where it was planted.
- Never break the application: background delivery, bounded queues, failure modes.
- What must not be logged: plaintext passwords, third-party personal data, raw session identifiers.
- Trusting the client address behind a proxy. Deduplication, and re-arming a decoy after a response.
- Lab 8: ship signals to an open source log stack on a separate channel and build one alert rule that
  needs no tuning. Compare it with the path from ten thousand events to two incidents.
- Objective: deliver a decoy touch to the people on call as an incident, not as a log line.

**Module 9. Operating without hurting yourself (45 min)**
- A forgotten decoy is technical debt: versioned inventory with an owner, and documentation so the next
  developer does not delete the strange row.
- Keeping QA, DAST and pentests from raising alerts: exclude by network source, never by User-Agent
  alone, and audit every change to that list.
- Metrics: false-positive rate, time to first touch, detection time against existing controls.
- Cut the attacker off or observe: decide before the incident.
- The limits: no real vulnerability as bait, no production data, no striking back, no silent
  deployment. Who in legal and engineering needs to know.
- Lab 9: add a CI test that fails when a decoy stops reporting, and fill in the one-page playbook.
- Objective: run decoys as a maintained control with an owner, tests and a response plan.

**Module 10. Capstone: red versus blue (105 min)**
- Teams receive an application they have not seen and 40 minutes to plan and deploy decoys across the
  four layers.
- Teams then attack another team's application against a checklist of OWASP Top 10 goals.
- Scoring: detections with zero false positives for the defenders; goals reached unseen for the
  attackers.
- Debrief: which decoys were touched first, which were spotted, which never fired and why.
- Objective: apply the whole method under time pressure to an unfamiliar codebase.

**Module 11. Your first week back (30 min)**
- One afternoon, three decoys: one route, one row, one account, and the test that verifies each.
- Before the first line of code: where the signal goes and who looks at it.
- Questions and further reading: OWASP AppSensor, MITRE Engage, Canarytokens, OpenCanary.

## Why this training, and how it differs

Most deception training is about honeypots: separate machines on a network, run by a security team. This
class is about detection points inside the application's real attack surface, written by the people who
write the application. It is closer to secure coding than to network defence, and it gives developers
and security teams a shared, testable artifact. The catalog it teaches was described in three lines of
the OWASP AppSensor guide more than a decade ago; this class turns those lines into working code,
attacked in the room.

## Trainer biography

**Diego Staino** is a cybersecurity professional with more than 15 years of experience in security
consulting, incident response, purple teaming and cyber deception. He is R&D+i Manager at BASE4 Security,
where he leads the company's research and development initiatives, and a professor of cybersecurity at
Universidad Nacional de Quilmes in Argentina. He is a Certified Incident Handler (ECIH), holds a degree
in Information Security and Communications, and is the author of open source tools and published
research on cyber deception and threat hunting.

Diego is an experienced trainer. He has taught hands-on cyber deception and active defense trainings at
Ekoparty every year since 2023, to about 20 students per edition, and was an instructor for U.S. Southern
Command (USSOUTHCOM) Cyber Training in 2024. He has presented talks, workshops and tool demonstrations
at Black Hat USA and Europe, DEF CON, RSA Conference, FIRST and Ekoparty. This class grew out of his
talk "Traps in Your Code: Cyber Deception Applied to the OWASP Top 10", presented at the OWASP Village
at Ekoparty 2026.

## Training and speaking experience

Use this list only if the form has a separate field for trainer experience. The two-paragraph biography
above already stands on its own.

**Trainings**
- Cyber Deception & Threat Hunting: Leading the Frontline of Active Defense. Ekoparty Trainings, 2025
  and 2026. About 20 students per edition.
- Active Cyber Defense: Hunt the Fox on His Land. Ekoparty Trainings, 2023 and 2024. About 20 students
  per edition.
- Four consecutive years and roughly 80 students trained in hands-on deception and active defense
  classes at Ekoparty.
- Instructor, U.S. Southern Command (USSOUTHCOM) Cyber Training, 2024.
- Professor of cybersecurity, Universidad Nacional de Quilmes, since March 2025. Teaching assistant,
  UTN Buenos Aires, 2022 to 2024.
- **[TODO, optional: length in days of the Ekoparty trainings.]**

**Workshops and hands-on sessions**
- Translating Threats into Deception Strategies. Workshop, RSA Conference 2025.
- Crisis in the Villa: Incident Response Simulation. Workshop, La Villa Hacker at DEF CON, 2025.
- Learning Deception by Doing: Attacking and Defending. La Villa Hacker at DEF CON, 2026.

**Talks on the subject of this class**
- Traps in Your Code: Cyber Deception Applied to the OWASP Top 10. OWASP Village, Ekoparty 2026.
- Tell Me a Lie: Operationalizing Cyber Deception Strategies. RSA Conference 2026.
- Tell Me a Lie: Deceiving the Sophisticated Attacker. Ekoparty 2025.
- From TTPs to Deception: Crafting Strategies for Effective Cyber Defense. FIRST Conference 2025.
- Cyber Deception Strategies: Where Is My Honeypot? La Villa Hacker at DEF CON, 2025.

## Supporting material

- Trainer site, with the full list of talks, tools and trainings: https://www.diegostaino.com/speaking
- Black Hat Europe 2026 presenter page:
  https://www.blackhat.com/europe/arsenal/schedule/presenters.html#diego-staino-47223
- Slides of the originating talk (Spanish): https://qdiegoq.github.io/talks/

## Technical requirements for the room

- Projector or screen with HDMI, and a second flip chart for the capstone scoreboard.
- Power at every seat (the call provides five power strips; confirm that covers the class size).
- Wireless internet is only needed on the first morning to pull container images; a local registry
  mirror on the trainer's laptop covers the case where the network is slow.

---

## Notes for you (not part of the submission)

**Terms of the call, as published on the Sessionize page**
- Classes of 1, 2 or 3 days; one application per class, several applications allowed.
- Closes 10 December 2026 at 23:59. The page shows Central European time in one place and "EST" in
  another. Submit by 23:59 Vienna time on 10 December to be safe.
- Submitters are notified the week of 11 January 2027; the program is announced the week of 25 January.
- Trainer share: 40% of net revenue up to 10,000 and 50% above it (the page mixes the dollar sign with
  "Euro"; ask which currency), plus a conference pass.
- Travel and accommodation are not reimbursed. The trainer supplies all student materials and is
  expected to promote the class.
- A trainer agreement has to be signed; its text is not on the page. Minimum enrolment and cancellation
  rules are not stated, so ask before booking travel.
- Submissions that read as marketing or contain a sales pitch are rejected.

**Income estimate (2-day class)**
- Students pay OWASP; you receive a share of net revenue. Vienna 2026 charged €2,550 for a 3-day class
  (€850 per day). A 2-day price was not published where I could read it, so €1,700 is inferred.
- "Net revenue" is not defined on the call page. The low column assumes OWASP deducts 25% for costs
  (my assumption); the high column assumes no deduction.

| Students | Gross to OWASP | Your share, 25% deducted | Your share, nothing deducted |
|---|---|---|---|
| 6 | €10,200 | €3,060 | €4,100 |
| 10 | €17,000 | €5,375 | €7,500 |
| 15 | €25,500 | €8,560 | €11,750 |
| 24 (full) | €40,800 | €14,300 | €19,400 |

- Formula: 40% of net up to 10,000, plus 50% of net above 10,000.
- Travel, hotel and student materials come out of your share, and tax may be withheld.
- Ask OWASP for the 2027 ticket price, the definition of net revenue and the minimum enrolment below
  which a class is cancelled.

**Decisions I made that you may want to change**
- Two days, agreed with you. Day 1 is the content of the talk turned into labs; day 2 is the operations
  half and the capstone. Only this one application is planned; no 1-day variant.
- Vendor-neutral throughout. The proposal never names LokiMesh or the AppSensor SDK, and the labs have
  students write the sensors by hand. Using the SDK in class would put the "no marketing pitch" rule at
  risk. BASE4 Security appears only in the bio.
- Bio and experience come from diegostaino.com and your Black Hat Europe 2026 presenter page. The bio
  uses "he", as your Black Hat bio does.
- The originating talk is named as on your site (OWASP Village at Ekoparty 2026). Your slides say
  "OWASP Buenos Aires" on the cover; change the wording if those were two separate events.
- Black Hat Europe 2026 (7-10 December) is listed as presented. It takes place before the call closes,
  but if you submit before 10 December, say "accepted" instead.
- Level set to intermediate, with every lab in both Flask and Express.

**Work this proposal commits you to**
- A vendor-neutral lab build. `demo/app-deception-flask` already has the Vendor Portal application and
  a five-step attack script, but it depends on the LokiMesh SDK and a DEV tenant. The class needs a
  version with hand-written sensors, a local signal collector and an Express twin.
- Labs 5 to 9 and the capstone application do not exist yet. They are to be built from the Flask demo,
  not from Cyber Deception Playground (your decision).
- An English deck. The current one is 31 slides in Spanish, sized for 30 minutes.
