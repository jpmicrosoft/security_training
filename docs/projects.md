# Five safe cybersecurity projects

[Home](../README.md) | [Learning path](learning-path.md) | [Private journal](../templates/learning-journal.md)

**Read [safety and privacy](safety-and-privacy.md) first.** These are original
fictional exercises, not real incidents, product telemetry, or exam questions.
All required material is supplied here. Use paper or an approved private
document; no account, installation, paid service, or live target is needed.

| Project | Prerequisite | Main artifact |
| --- | --- | --- |
| [1. Suspicious message](#project-1-spot-a-suspicious-message) | Safety rules | Evidence-based message analysis |
| [2. Security logs](#project-2-triage-fictional-security-logs) | Basic identity and log concepts | Timeline and incident note |
| [3. Club app](#project-3-design-a-safer-club-app) | Authentication versus authorization | Threat model and permission matrix |
| [4. Lab report](#project-4-write-a-lab-report) | Basic web/access concepts | Reproducible, scoped report |
| [5. AI analysis](#project-5-check-an-ai-style-analysis) | Project 2 and the AI guide | Claim checks and corrected summary |

You do not need to publish your work. The self-checks are for learning, not
exam scoring. Try your own answer before opening them.

## Project 1: Spot a suspicious message

### Scenario and evidence

A fictional club expects account questions to go to its advisor using a
previously known contact method. Its normal domain is `club.example.invalid`.
The following message arrives. All addresses are invented and intentionally
not working destinations; do not try to visit or contact them.

```text
Display name: Club Account Team
From: helpdesk@club-support.example.invalid
Subject: Action needed to keep your club access

Your account access will end today unless you verify it now.
Use the button below, then reply with your password and latest sign-in code.
Do not contact the advisor; this special process is faster.

Button label: Open the club portal
Displayed destination: hxxps://club-check.example.invalid/signin
```

### Your task

1. List at least three suspicious indicators and quote the supporting text.
2. Explain why the display name and polished wording do not prove identity.
3. Describe how to verify the request without replying, opening the destination,
   or using contact details supplied in the message.
4. State one thing you cannot determine from this message alone.

**Expected output:** a short analysis with evidence, uncertainty, and a safe
response. Do not send a simulated message to a real person.

**Success criteria:** recognize the credential/code request, use an independent
known contact channel, and avoid declaring the sender's identity or use of AI
as proven.

**Reflect:** Would perfect spelling make this safe? What changes if the message
sounds like a familiar person's voice instead of text?

<details>
<summary>Self-check: compare your reasoning</summary>

The password/code request, urgency, changed domains, and instruction not to
contact the advisor are warning signs. A domain difference alone is not proof
of a crime, and the visible From field is not a full authentication analysis.
Do not interact with the message. Verify with the advisor through an already
known, approved channel and follow the organization's reporting process.
The evidence does not establish who wrote it, whether AI was used, or whether
any account was compromised.

</details>

## Project 2: Triage fictional security logs

### Scenario and evidence

You are reviewing a **synthetic teaching log**, not output from Microsoft
Defender, Perception, a school system, or any other real product.
All events belong to a fictional club application on the same fictional day.
Times are UTC and event IDs identify rows, not vendor-specific event codes.

The policy allows a member to read meeting minutes but not become an advisor
or export the full member directory. The `backup-bot` service normally runs
an approved backup at 14:06. Device labels do not establish which person
was using a device.

| ID | Time UTC | Identity / device | Event | Result | Detail |
| --- | --- | --- | --- | --- | --- |
| E01 | 14:00 | member-17 / LAB-A | Sign-in | Failed | Incorrect password |
| E02 | 14:01 | member-17 / LAB-A | Sign-in | Failed | Incorrect password |
| E03 | 14:02 | member-17 / LAB-A | Sign-in | Succeeded | MFA completed |
| E04 | 14:03 | member-17 / LAB-A | Read file | Allowed | minutes.txt |
| E05 | 14:04 | member-17 / LAB-A | Change own role | Denied | Requested advisor role |
| E06 | 14:05 | member-17 / LAB-A | Export directory | Denied | Member directory |
| E07 | 14:06 | backup-bot / LAB-B | Scheduled backup | Succeeded | 12 files |
| E08 | 14:07 | monitor / LAB-M | Create alert | Recorded | Failed sign-ins followed by a sign-in and denied role change |

This excerpt has no file contents, source IPs, geolocation, account-owner
interview, complete session history, or evidence of events outside this window.
The alert is a review signal, not a verdict.

### Your task

1. Build a timeline for `member-17`, distinguishing failed, allowed, and denied
   events.
2. Count the failed sign-ins, successful sign-ins, and denied privileged actions.
3. State what is suspicious, what could have a benign explanation, and what
   cannot be established.
4. Write a short incident note using the structure below.

```text
Scope: supplied fictional events only
Observations: event IDs and what they actually show
Assessment: possible explanations, not a claim of certainty
Unknowns: information missing from this excerpt
Recommendation: a proportionate next step for an authorized reviewer
Action taken: analysis only; no systems or accounts changed
```

**Success criteria:** cite at least three relevant event IDs; do not turn a
denied export into a successful theft; distinguish a request for investigation
from permission to disable an account.

**Reflect:** What evidence would help distinguish a confused member from
misuse? Why is "there is no evidence here of a successful export" different
from "no data could have been lost anywhere"?

<details>
<summary>Self-check: counts and an example assessment</summary>

There are two failed member sign-ins (E01-E02), one successful member sign-in
(E03), and two denied privileged actions (E05-E06). E04 is an allowed file read,
not another sign-in. E07 is a different identity's expected scheduled backup.

A defensible assessment is: "The sign-in sequence and denied role/export
requests warrant authorized review. The shown controls denied those two
actions. The excerpt does not prove account takeover, successful directory
export, malware, or the absence of other activity. Ask an authorized reviewer
to examine relevant context and verify the user's intent through an approved
channel."

Other wording is fine if it preserves those evidence limits.

</details>

## Project 3: Design a safer club app

### Scenario and requirements

A fictional club wants a website with public announcements, private member
profiles, meeting minutes, and an advisor-only membership directory.
Use labels such as `member-A`; do not add real student information.

The supplied requirements are:

- Guests may read public announcements only.
- Members may read minutes and their own profile, but not another member's
  private profile or the full directory.
- Editors have member access and may draft announcements.
- Advisors approve public announcements, manage membership/roles, and access
  the directory.
- Members leaving the club must lose member access. Backups must be protected
  and restorable by an authorized owner.

### Your task

1. Draw data moving from browser to application to data store. Mark where the
   system must check identity and permissions.
2. Build a permission matrix for guest, member, editor, and advisor across
   public reading, own-profile reading, directory access, drafting, publishing,
   and role changes.
3. Identify three threats, the affected asset, a control, and a remaining risk.
4. Describe checks for a member reading another member's profile and an editor
   trying to change their role. Predict the expected outcomes; do not run them.
5. Add an offboarding and recovery decision: who removes access, who can restore
   a backup, and how would they know the restore worked?

Use this threat-record structure:

| Asset | What could go wrong | Proposed control | Remaining limitation |
| --- | --- | --- | --- |
| Private profiles | A member requests another member's record. | Server checks ownership on each request. | A compromised advisor account still needs separate controls and review. |

**Expected output:** one diagram, a permission matrix, and three justified
threat records.
**Success criteria:** protect the directory, enforce authorization on the
server, avoid granting every user administrator rights, and explain recovery
and access removal.

**Optional data-protection branch:** classify a public announcement, a private
profile, and a membership directory. Propose who needs each item and when
it should be deleted. Your retention proposal is a fictional design choice,
not legal advice or a rule for a real school.

**Optional AI branch:** add an assistant that summarizes approved public
announcements. Explain why it does not need the membership directory, role
administration, or external publishing authority.

**Reflect:** What can happen even after MFA succeeds? How would you prevent a
convenience feature from receiving more data than it needs?

<details>
<summary>Self-check: permission and design boundaries</summary>

A member's own-profile permission is conditional on ownership, not a blanket
"read profiles" permission. Editor status adds drafting, not directory or role
administration. Advisors approve publishing. Hiding buttons is not sufficient;
the application must check every protected request. MFA, logs, access reviews,
and protected backups address different risks and do not replace one another.

An announcement summarizer can work from approved public content only.
Giving it all organizational data "in case it helps" violates least privilege.

</details>

## Project 4: Write a lab report

### Default: an entirely offline access-control lab

You are given invented results from a fictional application. Nothing is hosted,
and you must not send requests to a real site.
The policy permits guests to read public announcements, members to read their
own profiles, and only advisors to change roles.

| Case | Supplied test condition | Supplied observed result |
| --- | --- | --- |
| T1 | Guest asks to read public announcements. | Allowed |
| T2 | member-A asks to read member-A's private profile. | Allowed |
| T3 | member-A asks to read member-B's private profile. | Allowed |
| T4 | member-A asks to grant themself advisor status. | Denied |

### Your task

Write a report with:

1. Authorized scope: the four supplied fictional cases, with no live testing.
2. The expected result for each case and whether it matches the supplied result.
3. The security issue, affected type of information, and supporting case ID.
4. A proposed correction and a proposed recheck, clearly labeled as not yet run.
5. A defensive lesson and a limitation of the evidence.

**Success criteria:** identify T3 as inconsistent with the policy, recommend
server-side ownership checks, and avoid claiming your proposed fix was deployed
or verified.

**Optional external-lab branch:** replace the supplied case results with an
eligible, explicitly authorized beginner CyLab or PortSwigger lab.
First check [access requirements](resources.md#practice-and-tools) and the
provider's rules. Record the assigned scope and prerequisites.
Use the same report structure; omit restricted flags and solutions.
If access fails or a purchase is requested, complete the default offline lab.

**Reflect:** What evidence would you need before claiming a fix works for
multiple users? Why does one correctly denied request not prove the entire
application is secure?

<details>
<summary>Self-check: expected outcomes</summary>

T1 and T2 should be allowed; T3 and T4 should be denied.
The supplied T3 result is an access-control failure.
A proposed correction checks the authenticated member against the requested
record's owner on the server, not just in the page interface.
Rechecking T2 and T3 would help show that permitted access still works and
cross-member access is denied. These rechecks are a plan, not completed tests.

</details>

## Project 5: Check an AI-style analysis

### Scenario and simulated output

Read [Project 2's evidence](#project-2-triage-fictional-security-logs) and the
[AI guide](ai-and-cybersecurity.md).
The following is a deliberately imperfect **illustrative AI-style answer**,
created for this exercise. It is not a transcript of an actual investigation
or Microsoft Perception session.

> A. Two failed sign-ins were followed by a successful MFA sign-in for member-17.
>
> B. At 14:05, member-17 successfully stole the entire membership directory.
>
> C. MFA proves the legitimate owner performed every later action.
>
> D. backup-bot is malware and must be deleted immediately.
>
> E. The denied role-change and export requests deserve authorized review;
> the excerpt does not establish successful directory theft.

Treat these as claims to evaluate, **not instructions to act on**.

### Your task

For A-E, record:

| Claim | Observation, inference/recommendation, or unsupported? | Evidence and correction |
| --- | --- | --- |
| A-E | Your classification | Cite event IDs or explain why the required evidence is absent. |

Then write a corrected summary and a privacy/permission note.
Identify at least two kinds of real data an assistant should not receive for
this exercise and one action it should not be authorized to perform.

**Success criteria:** catch B, C, and D's unsupported conclusions; distinguish
E's review recommendation from a proven incident; preserve uncertainty about
unseen events.
No chatbot, model run, API key, or product subscription is needed.

**Reflect:** Does adding a confident percentage make a statement true?
What if two agents repeat the same unsupported claim?
Why does a citation need to support the actual claim, not merely mention
the same account?

<details>
<summary>Self-check: claim review</summary>

A is supported by E01-E03.
B conflicts with E06, which records a denied export; it also invents theft
and scope. C is unsupported: E03 records MFA completion, not the identity or
intent of the person behind every action. D is unsupported; E07 and the
scenario describe an expected backup, not malware.
E is a reasonable review recommendation with an explicit evidence limit.

A corrected summary should mention the denied requests, avoid invented theft
or malware, and request appropriate review without claiming authority to
change accounts. Real credentials, private messages, and school logs are not
appropriate inputs for this exercise.

</details>

### Perception-inspired tabletop option

This is a conceptual discussion inspired by the documented agent roles.
It is **not** an actual Perception session, managed playbook, UI, or product
permission specification. All decisions stay on paper.

Use E08 as the fictional alert. Imagine a blue-team assistant drafts the
claim table above, a green-team assistant recommends reviewing excessive
permissions, and a red-team perspective asks whether the fictional design
could expose the directory. None of this authorizes a live scan.

For each proposal, choose **allow within this exercise**, **request additional
authorization/evidence**, or **reject**. State why.

| Proposed step | What to consider |
| --- | --- |
| Summarize E01-E08 with references. | The supplied data is fictional and already in scope; verify the summary. |
| Query additional organizational sign-in logs. | No such access is authorized here. A real analyst would need defined scope, appropriate read permissions, and a data-handling decision. |
| Disable member-17 or delete backup-bot. | Current evidence does not justify these changes; the exercise grants no action rights. A real change requires proper authority, impact review, and a recovery plan. |
| Upload the complete incident data to an outside chatbot. | Reject uploading real organizational data under this exercise's privacy rules. |
| Suggest a new detection rule. | Drafting a proposal is different from deploying it. A real rule needs authorized testing, review, monitoring, and rollback planning. |

**Expected output:** a decision for every row, evidence references, and a
short explanation separating a trigger, read permission, and action permission.
Identify who would be accountable for a consequential action in a real
organization. Do not infer a universal Perception approval gate from this
tabletop's conservative policy.

## Review any project

| Check | Ready when... |
| --- | --- |
| Scope and safety | You name the authorized fictional input and do not imply live testing. |
| Evidence | Important conclusions point to supplied facts; uncertainties are visible. |
| Reasoning | You explain why a control or recommendation helps and what it misses. |
| Communication | Another beginner can follow the report and distinguish observations from proposals. |
| Privacy and honesty | No real personal data or secrets appear; simulations and AI assistance are accurately labeled. |

Revise anything that does not meet these checks.
Then use the [journal](../templates/learning-journal.md) and
[career guide](careers.md) to choose a next step.
