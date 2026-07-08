# Reducing Phishing Risk in Financial Services
### A Compliance-Aligned Prevention Framework

## Overview

Phishing and social engineering remain the leading cyber threat vector in financial services, largely because they target people rather than infrastructure — and finance institutions hold both direct access to money and some of the strictest regulatory obligations of any industry. This project walks through the process of identifying that challenge, researching it, and designing a prevention framework that works within (not around) compliance requirements like PCI DSS, GLBA, and FFIEC guidance.

This repo documents the full process: problem identification, research, framework design, and a visual artifact mapping incident response to overlapping regulatory notification clocks.

## Methodology

This project was built using an AI-assisted research and design workflow:

1. **Problem scoping** — Used ChatGPT to surface the most cited cyber risk in financial services (phishing/social engineering) as a starting point.
2. **Solution research and design** — Worked with Claude (Anthropic) to research layered defenses (technical, human, and process-based controls), map them against real compliance frameworks, and stress-test assumptions (e.g., why training alone isn't sufficient, why compliance and security aren't the same thing).
3. **Visualization** — Used Claude's diagramming tools to turn the incident response process into a flowchart showing where regulatory notification deadlines actually start and how they run in parallel, not sequence.
4. **Synthesis** — Compiled the research into this case study format for portfolio use.

This is disclosed intentionally — the goal of this project is to demonstrate how to use AI tools effectively for security research and framework design, not to claim the underlying compliance research as novel personal expertise.

## The Challenge

Phishing and social engineering are consistently identified as the top cyber threat facing financial institutions because:

- They bypass most technical controls by targeting people directly.
- They scale cheaply for attackers — a single well-crafted email can compromise credentials, trigger fraudulent wire transfers (Business Email Compromise), or plant ransomware.
- Financial institutions are high-value, high-urgency targets — attackers exploit the pressure and time-sensitivity inherent in financial transactions.

## The Compliance Complication

Financial institutions can't simply "add more security tools." Every control has to survive regulatory scrutiny, and multiple overlapping frameworks apply simultaneously:

| Framework | Focus | Relevance to phishing |
|---|---|---|
| **PCI DSS** | Cardholder data protection | Requires MFA, training, and defined breach notification timelines for card data exposure |
| **GLBA / FFIEC** | Consumer financial data safeguards | Requires "reasonable safeguards" and incident notification within set windows |
| **State breach notification laws** | Consumer notification | Timelines vary by state (typically 30–60+ days) |
| **SEC disclosure rules** | Material incident reporting (public companies) | 4-business-day disclosure requirement for material breaches |

A common failure mode: institutions pass a PCI audit and still get breached, because PCI's scope is narrowly about cardholder data — a phishing attack that compromises a wire transfer approver, for example, can fall outside PCI's scope entirely while still causing real financial loss.

## The Framework

A layered defense across three levels:

**1. Technical controls**
- Email authentication (DMARC, DKIM, SPF)
- AI/ML-based email filtering beyond signature matching
- Phishing-resistant MFA (hardware security keys, not SMS)
- Zero Trust access verification

**2. Human layer**
- Continuous, role-specific phishing simulations (not annual compliance training)
- One-click reporting with fast, visible feedback
- A no-punishment reporting culture — treating false positives and self-reported clicks as wins, not failures
- Leadership participation in simulations, without exemption

**3. Process controls**
- Out-of-band verification for high-risk actions (e.g., a phone call to a known number before any wire transfer is executed)
- Dual-control / maker-checker approval for financial transactions
- Least-privilege access to limit blast radius
- Incident response playbooks with compliance timelines built in, not bolted on afterward

### The anchor recommendation

The single highest-leverage control is **phishing-resistant MFA combined with out-of-band verification for high-risk actions**. It's the one control that breaks the attack chain even after an employee clicks — credential theft doesn't work if MFA isn't phishable, and fraudulent transfers don't execute if a second, separate channel is required to confirm them. It also satisfies both goals at once: real security value and direct alignment with PCI DSS authentication requirements and GLBA's "reasonable safeguards" standard.

## Diagram: Incident Response Mapped to Compliance Timelines

![Phishing incident response flowchart showing the path from email delivery through employee reporting or compromise, security response, scope assessment, and four parallel regulatory notification clocks](assets/incident-response-diagram.svg)

The key insight this diagram is built to convey: once cardholder or consumer data is potentially in scope, an institution isn't managing **one** deadline — it's managing several parallel ones (PCI DSS, state law, GLBA/FFIEC, and potentially SEC), each with different triggers, owners, and evidence requirements. Treating these as sequential rather than parallel is a common and costly planning mistake.

## What Success Would Look Like (Metrics)

If implemented, this framework would be evaluated against:

- **Phishing simulation click-rate** — trending down over time
- **Report rate** — trending up (a rising report rate, even with a flat click rate, indicates a healthier reporting culture)
- **Time to containment** — from first report/detection to credential revocation or account lockdown
- **Time to regulatory notification** — measured against each framework's specific deadline
- **Audit findings** — reduction in repeat findings related to authentication and incident response documentation

## Repository Structure

```
├── README.md                          # This case study
├── assets/
│   └── incident-response-diagram.svg  # Compliance timeline flowchart
└── docs/
    └── framework-details.md           # (optional) expanded write-up per control layer
```

**Suggested branch structure** for documenting iteration (useful if you want the commit history itself to show process):
- `main` — final, polished case study
- `research` — initial problem scoping and framework notes
- `diagram-design` — diagram iterations
- `framework-v1`, `framework-v2` — if the control recommendations evolved through review

## Disclosure

This project was developed with AI assistance (ChatGPT for initial problem scoping, Claude for research, framework design, and visualization) as an explicit part of the demonstrated workflow. Compliance details (PCI DSS, GLBA, FFIEC, SEC timelines) should be verified against current official guidance before being applied in a real institutional context — this project is a portfolio case study, not compliance advice.
