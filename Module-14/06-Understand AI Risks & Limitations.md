# Understand AI Risks & Limitations

This module covers the common risks and limitations of AI systems in cybersecurity and explains why human oversight remains essential.

---

## 📚 Contents

- [1. Hallucinations](#1-hallucinations)
- [2. False Conclusions](#2-false-conclusions)
- [3. Missing Context](#3-missing-context)
- [4. Data Privacy Concerns](#4-data-privacy-concerns)
- [5. Human Validation Requirements](#5-human-validation-requirements)
- [Quick Revision Notes](#quick-revision-notes)
- [Interview One-Liners](#interview-one-liners)

---

# 1. Hallucinations

## Definition

A hallucination occurs when AI generates information that sounds correct but is actually incorrect, fabricated, or unsupported by evidence.

## Why It Happens

AI predicts responses based on patterns rather than true understanding.

## Security Example

AI states:

```text
This IP address is linked to ransomware activity.
```

However, no evidence exists to support that claim.

## Risks

- Incorrect investigations
- Wasted analyst time
- Poor security decisions

## Key Point

**Hallucination = AI makes things up.**

---

# 2. False Conclusions

## Definition

A false conclusion occurs when AI analyzes real data but reaches the wrong interpretation.

## Security Example

Logs show:

```text
100 failed login attempts
```

AI concludes:

```text
Brute-force attack detected
```

Reality:

```text
The user forgot their password.
```

## Risks

- Misleading investigations
- False positives
- Missed real threats

## Key Point

**False Conclusion = AI sees real data but interprets it incorrectly.**

---

# 3. Missing Context

## Definition

Missing context occurs when AI lacks important background information needed to accurately understand a situation.

## Security Example

AI detects:

```text
Large file transfer
```

AI concludes:

```text
Possible data theft
```

Missing context:

```text
The IT team is performing a scheduled backup.
```

## Risks

- Incorrect analysis
- False alerts
- Incomplete investigations

## Key Point

**AI only knows the information it is given.**

---

# 4. Data Privacy Concerns

## Definition

Data privacy concerns are the risks associated with exposing sensitive or confidential information when using AI systems.

## Examples of Sensitive Data

- Passwords
- Customer information
- Employee records
- Financial information
- Internal company documents

## Security Example

An analyst uploads an incident report containing sensitive customer data into an unapproved AI tool.

## Risks

- Data exposure
- Compliance violations
- Security breaches

## How to Reduce Risk

- Use approved AI tools
- Follow company policies
- Share only necessary data
- Remove sensitive information when possible

## Key Point

**Sensitive data must always be protected when using AI.**

---

# 5. Human Validation Requirements

## Definition

Human validation means that AI-generated outputs must be reviewed and verified by humans before action is taken.

## Why It Matters

AI can:

- Hallucinate
- Reach false conclusions
- Miss context
- Make mistakes

## Security Example

AI recommends blocking an IP address.

Before taking action, an analyst verifies:

- Logs
- Alerts
- Business impact
- Supporting evidence

## SOC Workflow

```text
Logs → AI Analysis → Human Review → Action
```

## Key Point

**AI assists, humans decide.**

---

# Quick Revision Notes

| Topic | Purpose |
|---------|---------|
| Hallucinations | AI generates incorrect information |
| False Conclusions | AI reaches the wrong interpretation |
| Missing Context | AI lacks important background information |
| Data Privacy Concerns | Sensitive information may be exposed |
| Human Validation Requirements | Humans must verify AI outputs |

---

# Interview One-Liners

### Hallucinations
AI generates information that is incorrect or unsupported by evidence.

### False Conclusions
AI analyzes real data but reaches an incorrect judgment.

### Missing Context
AI lacks the background information required for accurate analysis.

### Data Privacy Concerns
Sensitive information may be exposed or mishandled when using AI systems.

### Human Validation Requirements
Humans must review and verify AI-generated outputs before taking action.

---

# Key Takeaway

AI can improve security operations, but it is not perfect. Analysts must understand its limitations, protect sensitive data, and verify AI-generated results before making security decisions.
