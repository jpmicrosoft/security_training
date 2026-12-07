# AI and cybersecurity

[Home](../README.md) | [Learning path](learning-path.md) | [AI project](projects.md#project-5-check-an-ai-style-analysis)

**You can learn this entire section without using an AI service.**
Read the examples, then evaluate the supplied simulated analysis.
Accounts, subscriptions, API keys, and real security data are unnecessary.

## Three changes to understand

Microsoft's [AI security guidance](resources.md#r8-microsoft-ai-security-and-perception)
describes changes to attackers, defensive work, and the technology being
protected. The examples below are original teaching scenarios, not claims
that every organization uses these capabilities or that AI always performs well.

| Change | What it can look like | What a learner should do |
| --- | --- | --- |
| Attackers use AI | More convincing phishing, impersonation/deepfakes, faster analysis of stolen data, or automation of existing attacks. | Verify sensitive requests through a known, independent channel. Good grammar or a familiar-sounding voice is not identity proof. |
| Defenders use AI | Drafting an incident summary, explaining logs, proposing a query, grouping alerts, or prioritizing findings. | Check the underlying events, test proposed logic in an authorized environment, and separate observations from guesses. |
| AI systems need protection | An assistant can expose private data, trust hostile retrieved text, or misuse a connected tool. | Protect identities, data, software, and permissions as well as evaluating model output. |

AI does not make every suspicious message AI-written. A message's style alone
cannot establish who wrote it or which tool they used.
Similarly, a polished incident summary is not proof that its conclusions are
supported.

## Where AI helps and where people remain responsible

An assistant might turn a long event list into a draft timeline, suggest
questions an investigator overlooked, or explain an unfamiliar term.
That can be useful. But it might omit a denied action, invent a source, confuse
two accounts, or overstate the cause of an alert.

Human responsibilities include defining the problem, checking evidence,
understanding impact, choosing proportionate action, protecting privacy, and
explaining decisions. An organization remains responsible for what it permits
an agent to do.

**Try this reasoning pattern:**

1. Identify the exact question and allowed evidence.
2. Mark each claim as an observation, an inference, or unsupported.
3. Check the original event, document, or official reference.
4. State what is unknown and what additional authorized evidence would help.
5. Separate a recommendation from permission to execute it.

Do not run a suggested command or approve a consequential action simply
because the answer sounds certain. Confidence wording is not an accuracy
measurement, and a displayed rationale still needs verification.

## Protecting AI systems

These beginner-friendly examples draw on the
[OWASP AI-security reference](resources.md#r9-owasp-ai-security).
They are conceptual risks, not instructions to attack a live service.

| Risk | Fictional example | Defensive idea |
| --- | --- | --- |
| Prompt injection | A document being summarized contains text trying to redirect the assistant away from its task. | Treat retrieved text as data, not authority. Limit connected tools and verify consequential actions. |
| Sensitive-information disclosure | An assistant includes private club membership details in a public answer. | Minimize input data, enforce access controls, and check outputs before sharing. |
| Excessive agency | A summarizing assistant also has permission to delete accounts. | Remove unnecessary action rights; require appropriate review for high-impact changes. |
| Data or model poisoning | Untrusted examples or retrieved documents distort an analysis. | Check provenance, review data changes, and evaluate against trustworthy examples. |
| Misinformation | A confident summary claims a denied export succeeded. | Compare every important claim with evidence; acknowledge missing context. |
| Improper output handling | Another system blindly executes generated text as an instruction. | Validate outputs and keep data separate from executable actions. |
| Unbounded consumption | An agent repeatedly calls an expensive service without a useful result. | Use scoped tasks, usage limits, monitoring, and a way to stop work. |

A safety message in a prompt is not a substitute for real access controls.
Adding AI does not remove ordinary software risks such as weak authentication,
unpatched dependencies, exposed storage, or insecure backups.

## Microsoft Perception: a case study

**Free documentation; enterprise product access is not part of the free student
path.** Product facts and access conditions were checked on 2026-12-07; the
[catalog entry](resources.md#r8-microsoft-ai-security-and-perception) contains
the official sources and licensing boundary.

Microsoft calls the product **Perception**. Its documentation describes a
multi-agent security system surfaced through the Microsoft Defender portal.
It is more than a chatbot: agents can use organizational security context,
coordinate work, and perform permitted actions.

### Understand the agent roles

| Category | Documented purpose | Student-level connection |
| --- | --- | --- |
| Red team | Assess exposures and potential attack paths in authorized environments. | Ask what could go wrong in a fictional design. Do not scan or test school/public systems. |
| Blue team | Detect, triage, and investigate threats. | Review Project 2's evidence and explain whether an alert supports a conclusion. |
| Green team | Help prioritize remediation and improve security posture. | Propose a narrower permission or a better review process, and explain its trade-offs. |

These category descriptions are not a promise that every agent can perform
every action. Microsoft documents specific boundaries for each agent.
For example, the Recon Agent is described as read-only analysis of visible
Azure resources, not authority to exploit or modify them.

Other documented examples include threat-intelligence extraction, alert
triage, attack investigation, detection authoring, and posture prioritization.
They show possible assistance for analysts; they do not prove a particular
output is correct.

### Playbooks, sessions, and permissions

A **playbook** coordinates agents toward a security outcome. Outputs from one
agent can become inputs to another. A **session** records a run's activity
and outputs so people can inspect the work.
The reviewed documentation says Perception's playbooks are Microsoft-managed;
users cannot create, edit, or delete them. The tabletop in this hub is not
a custom Perception playbook.

Keep three questions separate:

| Question | Why it matters |
| --- | --- |
| What starts the work? | A person or supported automation rule can initiate a session. |
| What can the agent read? | Its identity, permissions, and connected data sources limit available evidence. |
| What may it change? | Action rights and applicable approval gates are distinct from read access or the ability to start work. |

Perception uses agent identities and role-based permissions.
More data and more privileges are not automatically better. Excessive access
increases potential harm; missing or outdated data can also make an analysis
incomplete.

### Human supervision and limitations

Microsoft documents monitoring sessions, reviewing evidence and outputs,
approving or rejecting actions at applicable approval gates, redirecting work,
and stopping sessions. **Do not assume every automated action pauses for
approval.** Check the specific agent, configuration, and action.

The application card warns about inaccurate, incomplete, outdated, biased,
or ungrounded outputs and dependence on available data and permissions.
Some capabilities have preview-specific restrictions.
Neither enterprise branding nor a cited explanation guarantees correctness
or universal confidentiality. Data handling and processing geography require
their own organizational review.

The setup documentation requires enterprise licensing, authorized setup,
Defender permissions, and pay-as-you-go billing. This guide deliberately
does not walk students through enabling them.

### Learn the workflow without the product

Use [Project 5's Perception-inspired tabletop](projects.md#perception-inspired-tabletop-option):
review fictional agent findings, identify evidence, and decide which proposed
actions need additional authorization or should be rejected.

It is an **authored simulation**, not an actual Perception session, output,
interface, or performance test. No tenant, agent identity, integration, billing,
or organizational data is involved.

Useful study connections:

| Interest | Later Microsoft study route |
| --- | --- |
| Investigation and KQL | [SC-200](certifications.md#sc-200-security-operations-analyst-associate) |
| Identity and access governance | [SC-300](certifications.md#sc-300-identity-and-access-administrator-associate) |
| Data protection | [SC-401](certifications.md#sc-401-information-security-administrator-associate) |
| Cloud and AI workload protection | [SC-500](certifications.md#sc-500-cloud-and-ai-security-engineer-associate) |
| Architecture and governance | [SC-100](certifications.md#sc-100-cybersecurity-architect-expert), an advanced future destination |

These are learning connections, not an official Perception certification or
a claim that every exam tests this product.

## What this means for careers

Some tasks can be assisted or automated, while reviewing outputs, governing
agent permissions, evaluating AI systems, and protecting their data add
responsibilities. The amount of change varies by organization and role.
Do not assume that a job will disappear, that a new title guarantees employment,
or that a product replaces all entry-level learning.

Build networking, operating-system, identity, data-literacy, and communication
skills alongside AI literacy. Practice explaining why an answer is wrong,
not just asking for another answer. Learn to document evidence, uncertainty,
and the limits of your authority.

## Optional live AI use

Only consider a live assistant after reviewing its age/account requirements,
school/guardian rules, privacy, and current costs. Use invented non-sensitive
input, and record the assistance honestly. Do not give it system access.
The [safety guide](safety-and-privacy.md#apply-the-same-rules-to-ai) applies.

**Next:** complete the supplied [AI verification project](projects.md#project-5-check-an-ai-style-analysis)
and explain your corrections without relying on a model.
