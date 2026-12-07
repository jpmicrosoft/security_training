# A beginner learning path

[Home](../README.md) | [Resources](resources.md) | [Projects](projects.md)

Start at milestone 1 and move on when you can explain the outcome in your own
words. There is no deadline. Repeating an exercise with a better explanation
is progress.

**Core materials are all here.** You need a permitted browser and paper or an
approved private document. External reading and labs are optional enrichment.
The [catalog](resources.md) holds their costs and access requirements.
Neither a blocked website nor an unavailable account should stop this path.

| Milestone | What you will produce |
| --- | --- |
| [1. Start safely](#milestone-1-start-safely) | A permission decision and fictional account-safety checklist. |
| [2. Understand the foundations](#milestone-2-understand-the-foundations) | An annotated network diagram and plain-language explanations. |
| [3. Think like a defender](#milestone-3-think-like-a-defender) | A phishing analysis and evidence-based incident note. |
| [4. Understand AI](#milestone-4-understand-ai) | A corrected simulated AI analysis with evidence references. |
| [5. Explore a specialization](#milestone-5-explore-a-specialization) | A design or lab report in an area you enjoy. |
| [6. Choose your next step](#milestone-6-choose-your-next-step) | A private portfolio piece and an achievable learning goal. |

## Milestone 1: Start safely

**Prerequisites:** none. **Free starting point:** [safety and privacy](safety-and-privacy.md).

Cybersecurity protects information and systems so people can use them safely.
Three useful goals are:

- **Confidentiality:** only the right people can see information.
- **Integrity:** information and systems are not changed without authorization.
- **Availability:** authorized people can use them when needed.

For a fictional club, protecting its member list is confidentiality, preventing
unauthorized changes to announcements is integrity, and being able to restore
its website after a failure supports availability.

### Practice without an account

Decide whether each activity is allowed:

| Situation | Your decision |
| --- | --- |
| Analyze the invented log printed in this hub. | Explain why this does not contact a real system. |
| Test a public website because anyone can visit it. | Explain why public access is not testing permission. |
| A friend gives you their school password and asks you to "check security." | Explain why this is not authorization from the system owner. |

Then design an account-safety checklist for the fictional club: unique
passwords, an approved password manager, MFA where available, private recovery
codes, and independent verification of unexpected sign-in requests.
Do not record your own account settings or secrets.

**Self-check:** only the supplied-data activity is authorized here. For the
others, stop rather than testing. You should be able to describe the permission
and data boundaries without looking at the rules.

**Evidence:** your three decisions and the fictional checklist.
**Next:** learn what you are protecting.

## Milestone 2: Understand the foundations

**Prerequisite:** milestone 1. **Free starting point:** the explanations below.
For more depth, choose [Microsoft Learn](resources.md#r2-microsoft-learn-foundations)
or [Cisco's introductory courses](resources.md#r3-cisco-networking-academy);
their accounts or installations are not required here.

### Computers and files

A computer's processor runs instructions. Memory holds working data; storage
keeps files beyond the current session. An operating system, such as Windows
or Linux, manages hardware, files, users, and application permissions.
An application uses those services to do a job.

Files can contain text, pictures, data, or executable instructions.
A familiar filename or extension does not prove a file is safe.
Updates can fix known weaknesses; backups help recovery but must be protected
and tested. Neither replaces access control.

A command-line interface accepts text instructions rather than button clicks.
Commands can read, change, or delete things using the caller's permissions.
You do not need to run any commands here. Explain why copying an unfamiliar
command from a video or AI answer is not a safe learning shortcut.

### Networks and the web

A network connects devices. An IP address helps route traffic to a destination;
a port helps identify a service there. DNS helps translate a name into address
information. A router forwards traffic between networks.
HTTP defines web requests and responses. HTTPS uses TLS to protect the
connection; it does not guarantee that a website or its content is trustworthy.

Use this **fictional diagram**, not a real school-network map:

```text
Student browser --> Router --> Network --> Club web application
     |                                          |
     +--> DNS lookup                       Permission check
                                                |
                                          Club data store
```

In a simplified real web visit, the browser resolves a name, connects to the
server, establishes a protected connection for HTTPS, and sends a request.
The application checks the request and, where needed, the user's identity and
permissions before returning a response. These steps can involve caching,
other services, and failures; this diagram is a teaching model.

### Identity and access

**Authentication** checks who an identity is.
**Authorization** checks what that identity may do.
Being signed in is not permission to read every file or change every role.
**Least privilege** gives only the permissions needed for a task.
MFA strengthens sign-in but does not make an account or every later action
automatically trustworthy.

In cloud services, the provider and customer have different security
responsibilities. The exact split depends on the service.
Renting an application does not remove responsibility for users, permissions,
or the data you upload.

### Practice and evidence

Copy the diagram and annotate where DNS, HTTPS, authentication, and authorization
fit. Add one possible problem and one protection, such as a stolen account and
a permission check that still prevents changing roles.

Answer:

1. What is the difference between memory, storage, and an operating system?
2. Why can a signed-in club member still be denied access to the member directory?
3. Why does a padlock not prove a message's request is legitimate?
4. Which responsibility would remain with a club using a hosted application?

**Self-check:** a member needs explicit permission for the directory; TLS
protects transport, not the sender's intentions; the club still controls its
membership and data-handling choices. Do not describe the diagram as a packet
capture or claim you tested a network.

**Next:** apply these concepts to evidence.

## Milestone 3: Think like a defender

**Prerequisites:** milestones 1-2.
**Free starting point:** [Project 1](projects.md#project-1-spot-a-suspicious-message),
then [Project 2](projects.md#project-2-triage-fictional-security-logs).

An **event** is a recorded occurrence. An **alert** is a signal that something
may deserve attention. An **incident** is an assessed security problem, not
simply any alarming-looking line.

Separate three things in your notes:

| Type | Example |
| --- | --- |
| Observation | "The supplied log records a denied export." |
| Hypothesis | "Someone may be trying to access data beyond their role." |
| Next step | "Ask an authorized analyst to review the related events." |

A failed sign-in could be a typo, an attack, or something else.
An allowed sign-in does not identify the human behind the keyboard.
A short log excerpt may omit relevant events.
Good analysts communicate uncertainty rather than inventing a complete story.

**Practice:** use the supplied message and logs only.
Identify suspicious indicators, build a timeline, and write an incident note
that cites event IDs. Do not visit the message's destination, contact anyone,
or change an account.

**Evidence:** one phishing analysis and one short incident note.
**Self-check:** every factual conclusion points to supplied evidence, and
missing information is explicitly identified.
**Next:** evaluate how AI might help or mislead this work.

## Milestone 4: Understand AI

**Prerequisite:** milestone 3.
**Free starting point:** [AI and cybersecurity](ai-and-cybersecurity.md).

AI affects both sides of security: attackers can use it, defenders can use it,
and AI systems themselves need protection. A useful answer is not necessarily
a correct one; an agent with connected tools can also act on a wrong answer.

Read the [Microsoft Perception case study](ai-and-cybersecurity.md#microsoft-perception-a-case-study)
as an example of enterprise security work, not a signup instruction.
Then do [Project 5](projects.md#project-5-check-an-ai-style-analysis).
It supplies a deliberately imperfect **teaching example**, not a record of a
live investigation. No AI account, model run, API key, tenant, or paid product
is needed.

**Evidence:** classify the simulated claims, correct unsupported statements,
and state what information or authority an assistant should not receive.
The Perception-inspired tabletop is an optional deeper discussion.

**Self-check:** you can explain why a denied action does not prove successful
theft, and why useful analysis does not authorize an account change.
**Next:** choose an area that interests you.

## Milestone 5: Explore a specialization

**Prerequisites:** milestones 1-4.
**Free starting point:** choose one row. All choices work on paper.

| Interest | Account-free activity | Optional enrichment |
| --- | --- | --- |
| Security operations and investigation | Improve Project 2's timeline and escalation note. | Read about the [SC-200 route](certifications.md#sc-200-security-operations-analyst-associate). |
| Identity and application security | Complete [Project 3](projects.md#project-3-design-a-safer-club-app), including the permission matrix. | [PortSwigger reading](resources.md#r5-portswigger-web-security-academy) or the SC-300 route. |
| Puzzles and technical problem solving | Complete [Project 4's offline alternative](projects.md#project-4-write-a-lab-report). | An eligible beginner [CyLab challenge](resources.md#r4-cylab-security-academy). |
| Data protection and governance | Use Project 3 to classify fictional documents and justify who may access them. | The SC-401 route and [Microsoft foundations](resources.md#r2-microsoft-learn-foundations). |
| Cloud and AI security | Extend Project 3 with a read-only assistant and draw its data/permission boundary. | The SC-500 study route, later, after cloud-administration foundations. |
| AI assurance and oversight | Complete [Project 5's tabletop](projects.md#perception-inspired-tabletop-option). | [OWASP's AI risks](resources.md#r9-owasp-ai-security). |

Optional scripting comes **after** understanding the task. For example, later
you could count fictional log outcomes using a language you are learning.
Manual counting is sufficient here. Never use automation to collect real
people's data or test additional targets.

**Evidence:** a design, a revised investigation, or a lab report with a
defensive lesson and clear limitations.
**Self-check:** explain why your proposed control helps and what it does not
solve. Completing a paper scenario is not the same as administering a product.
**Next:** choose what to study more deeply.

## Milestone 6: Choose your next step

**Prerequisite:** one specialization activity.
**Free starting point:** [career exploration](careers.md).

Choose one project and use the [journal template](../templates/learning-journal.md)
to turn it into a private, sanitized portfolio piece.
Include the problem, authorized scope, evidence, decisions, limitations, and
what you would improve. Clearly label fictional data and any AI assistance.

Compare two roles based on their actual tasks. Choose one next learning goal
and the free resource you will use. A goal could be "explain access control
well enough to review a fictional permission matrix," not "buy three exams."

If certifications interest you, read the [study roadmaps](certifications.md).
An exam is optional; advanced Microsoft routes are future destinations, not
requirements to finish this path.

**Completion evidence:** one clear project report, two compared roles, and one
next goal. Explain your work without an assistant and answer a new "what if?"
question about the scenario. Keep the report private unless sharing is
appropriate and explicitly reviewed.

You have finished the core path without purchasing anything.

## Small glossary

| Term | Plain-language meaning |
| --- | --- |
| Asset | Something worth protecting: data, a device, a service, or trust. |
| Threat / vulnerability / risk | A possible cause of harm / a weakness / the possibility and impact of harm in context. |
| Control | A safeguard, such as access restrictions, a backup, or a review process. |
| Authentication / authorization | Checking identity / deciding allowed actions. |
| MFA | Multifactor authentication: using different types of verification factors. |
| Least privilege | Giving only the access necessary for a task. |
| DNS / IP / HTTP / TLS | Name lookup / network addressing / web messages / protection for a connection. |
| Log / alert / triage | Recorded events / a signal to investigate / sorting and assessing what needs attention. |
| False positive | A detection that flags something as a threat when it is not one. |
| SOC / SIEM | Security operations center / a system for collecting and analyzing security events. |
| KQL | Kusto Query Language, used to search and analyze data in tools such as Microsoft Sentinel. |
| CTF | Capture the flag: a deliberately designed, authorized learning puzzle. |
| Encoding / encryption | Changing a representation / protecting content using cryptographic keys. Encoding alone is not secrecy. |
| LLM / agent / grounding | A text-generating AI model / software that can use tools to pursue a task / supplying relevant context to a model. |
| RBAC / DLP | Role-based access control / data loss prevention. |
| Tenant / cloud workload | An organization's service environment / an application or service running in cloud infrastructure. |
| GRC / CPE | Governance, risk, and compliance / continuing professional education. |
