# Tools and safe practice

[Home](../README.md) | [Safety](safety-and-privacy.md) | [Projects](projects.md)

**A tool is not permission.** Use the supplied fictional material first.
All activities on this page have a no-install, no-account alternative.
The [catalog](resources.md) is the source for costs, accounts, and limitations.

## Your first toolkit

| Tool | What to practice | Restricted-device alternative |
| --- | --- | --- |
| Paper or an approved private editor | Notes, timelines, diagrams, and evidence references. | Paper alone is sufficient. |
| Browser Find | Locate an event ID or term in these guides. | Read and mark the supplied text manually. |
| Browser developer tools, if permitted | Inspect the text/HTML of a public teaching page to see how a heading is represented. | Read the HTML example below. |
| [CyberChef](resources.md#r6-cyberchef), optional | Decode a short, invented Base64 string. | Use the supplied decoded text and explain the transformation. |
| [CyLab](resources.md#r4-cylab-security-academy) or [PortSwigger](resources.md#r5-portswigger-web-security-academy), optional | A provider-assigned beginner challenge after access review. | Use Project 4's offline evidence. |

Do not install extensions, disable browser protection, or open a console to
paste commands. Do not copy real network requests, cookies, or account details
from developer tools into a report.

### Understand a page without changing it

HTML describes a page's structure. This invented snippet represents a heading
and a paragraph:

```html
<h1>Club announcements</h1>
<p>Only approved announcements appear here.</p>
```

Changing what a browser displays would not prove you changed the server or
gained permission. Similarly, hiding a button does not enforce authorization:
the server must check whether an action is allowed.

Optional: on a permitted public reading page, use your browser's built-in
Inspect view to locate a heading. Do not alter requests or interact with
someone else's account. If developer tools are disabled, the snippet above
teaches the same basic distinction.

## Decode fictional text

**Goal:** distinguish encoding from encryption.
**Prerequisites:** none beyond the safety rules.

This is an original, harmless text example, not a credential or hidden command:

```text
SGVsbG8sIGRlZmVuZGVyIQ==
```

If allowed, open [CyberChef through its catalog entry](resources.md#r6-cyberchef),
paste that string into Input, and add the `From Base64` operation to the recipe.
The expected output is:

```text
Hello, defender!
```

**No-tool alternative:** use the input/output pair as supplied.
Explain that Base64 changes how bytes are represented and needs no secret key
to decode. It does not keep a message confidential.
An encoded string is not automatically malicious, and decoding an unknown
string does not make it safe to execute or open.

**Evidence:** record the input, operation, output, and a one-sentence explanation.
Use only invented strings. Do not paste passwords, cookies, or real logs into
any analysis website.

## Read a network story

**Goal:** connect DNS, transport protection, and application permissions.
This is an invented teaching table, **not an actual packet capture, real
protocol transcript, or output from Wireshark**.

| Step | Fictional observation | Question |
| --- | --- | --- |
| N1 | A browser asks its DNS resolver for the club service's address. | Is DNS the same as signing in? |
| N2 | A connection to the service is established. | Does connection success prove authorization? |
| N3 | The browser and service establish a TLS-protected connection. | Does transport protection prove the content is trustworthy? |
| N4 | The application receives a request to read public announcements. | Which layer decides whether the request is allowed? |
| N5 | The application returns the public announcement text. | Would a private member-directory request need a different permission decision? |

N4-N5 represent application-side knowledge. A packet viewer without the
necessary decryption context would not automatically reveal HTTPS paths,
passwords, or response contents.

**Self-check:** DNS helps locate a service; connection and TLS success do not
grant application permissions. The application must enforce its access policy.
**Evidence:** annotate the table and add a hypothetical denied request without
contacting a system.

## Optional local tools

These are not needed to complete the hub.
Ask the device owner or administrator before installation.

| Tool and official source | Suitable separate activity | Boundaries |
| --- | --- | --- |
| [Wireshark](resources.md#r7-wireshark) | Open an educator-approved, non-sensitive teaching capture after learning networking. | No live school/home/public-network capture is authorized here. Do not assume every sample capture is safe or appropriate. |
| [Burp Suite Community Edition](resources.md#r5-portswigger-web-security-academy) | Follow an eligible PortSwigger lab's instructions against its assigned target only. | Do not proxy ordinary browsing or school accounts. Installation, browser certificates, and lab tooling need explicit permission. |

Use the network-story table or
[offline access-control lab](projects.md#project-4-write-a-lab-report)
if you cannot use a local tool. Do not buy a tool to remove a school restriction.

## Optional Linux security distributions

A **Linux distribution**, or **distro**, packages the Linux operating system
with selected software and settings. Some distributions bundle security-testing
tools; others focus on defensive monitoring. A security-focused name does not
make every task safe, make a computer invulnerable, or grant testing permission.

**Learn Linux basics before a security toolbox:** files and directories, users
and permissions, processes, networking, package updates, and careful command-line
use. None of these distributions is required to complete the hub.
You do not need to replace your current operating system or install all three.
The [catalog](resources.md#linux-security-distributions) records official sources,
free scope, hardware requirements, and optional paid extras.

| Distribution | Main purpose | Beginner guidance | No-install practice |
| --- | --- | --- | --- |
| [Kali Linux](resources.md#r15-kali-linux) | Authorized penetration testing, security auditing, and forensics. | A later toolbox, not the recommended first Linux desktop. Learn Linux and networking first, then follow a specifically authorized lab. | [Project 4](projects.md#project-4-write-a-lab-report): explain scope, evidence, and a proposed recheck. |
| [Parrot OS](resources.md#r16-parrot-os) | Home Edition for everyday Linux use; Security Edition adds a security-testing toolkit. | Home can be considered for separate, approved Linux practice without the bundled testing tools. Security Edition still requires technical foundations. | [Project 3](projects.md#project-3-design-a-safer-club-app): reason about users and permissions. |
| [Security Onion](resources.md#r17-security-onion) | Defensive monitoring, alert investigation, threat hunting, and log analysis. | A later SOC platform, not a lightweight replacement for a normal desktop. Learn Linux, networking, and logs before planning a deployment. | [Project 2](projects.md#project-2-triage-fictional-security-logs): build a timeline and assess an alert. |

### Choose without installing

Write a short recommendation for each fictional learner:

1. A beginner wants to understand Linux files and permissions.
2. A learner with Linux/networking foundations has permission for a provider's
   assigned testing lab and needs a compatible toolbox.
3. A learner enjoys investigating alerts and wants to explore defensive work.

**Evidence:** name the learning goal, a suitable option or reason to defer it,
one prerequisite, one permission boundary, and an account-free activity.
**Self-check:** foundations come first; Kali or Parrot Security may fit the
authorized testing lab; Security Onion fits later defensive investigation.
No scenario requires downloading an image, buying hardware, or renting a cloud VM.

### Before a separate hands-on Linux lab

A **virtual machine (VM)** runs a guest operating system inside a host computer.
It still consumes the host's memory, processor, and disk resources.
A VM can reach real networks depending on its configuration; it is **not
automatically an isolated lab**.

- Get explicit device-owner and school/guardian approval where applicable.
  Prefer a mentor-configured lab VM or approved lab machine over replacing an
  everyday operating system. Have the authorized owner verify network isolation
  and the allowed targets before any testing.
- Use official images and the project's checksum/signature-verification guidance.
  Keep the system updated. Review backups and recovery before any installation;
  installers and USB-imaging tools can erase existing data.
- Do not change managed boot/security settings, bypass restrictions, or connect
  a monitoring sensor to school/home traffic for these exercises. Use only
  educator-reviewed, non-sensitive sample data in any separately approved lab.

If hardware, permissions, or compatibility are unsuitable, use the paper
activity instead. Free software does not include free hardware, hosting,
professional support, or permission to monitor other people.

## Before an external lab

Confirm the assigned target and allowed actions, age/account eligibility,
device permissions, cost, privacy settings, and solution-sharing rules.
Stay within the provider's scope; do not test adjacent systems, other learners,
or the provider's main website.

An introductory free room is not proof a whole learning path is free.
Stop at a paywall and return to the offline alternative rather than entering
a card or activating a trial.

Keep a report with what you were authorized to do, what you observed, what you
learned, and what remains uncertain. Do not publish flags, restricted solutions,
or account information. Use [Project 4](projects.md#project-4-write-a-lab-report)
for the report structure.
