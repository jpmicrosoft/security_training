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
