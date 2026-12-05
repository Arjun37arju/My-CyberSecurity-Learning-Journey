Understand Prompt Engineering for SOC Analysts

## Table of Contents

1. [Prompt Design Fundamentals](#1-prompt-design-fundamentals)
2. [Threat Investigation Prompts](#2-threat-investigation-prompts)
3. [Log Analysis Prompts](#3-log-analysis-prompts)
4. [Incident Response Prompts](#4-incident-response-prompts)
5. [Threat Hunting Prompts](#5-threat-hunting-prompts)
6. [Common Prompting Techniques](#6-common-prompting-techniques)

---

## 1. Prompt Design Fundamentals

### Definition

**Prompt Engineering** is the process of writing clear and specific instructions to an AI model to get accurate, relevant, and useful responses.

A **prompt** is the instruction or question given to an AI model.

### Why is Prompt Engineering important?

SOC analysts use AI tools to:

- Analyze security alerts.
- Investigate suspicious activities.
- Understand logs.
- Identify potential threats.
- Recommend incident response actions.

Clear prompts help AI provide more useful results.

### Main Elements of a Good Prompt

1. **Role:** Tell the AI what role it should act as.
2. **Context:** Provide background information.
3. **Task:** Clearly explain what the AI should do.
4. **Input Data:** Provide relevant logs, alerts, or evidence.
5. **Output Format:** Specify how the response should be presented.

### Example: Role-Based Prompting

```text
Act as a SOC analyst.

Explain what a brute-force attack is.

Include:
1. How it works.
2. Common indicators.
3. Potential risks.
4. Prevention methods.

Present the answer in bullet points.
```

### Best Practices

- Use clear and specific instructions.
- Provide relevant context.
- Include necessary security data.
- Specify the expected output format.
- Avoid sharing passwords, API keys, or sensitive information.
- Verify AI-generated findings before taking action.

### Important Point

**Good Prompt = Clear Instructions + Relevant Context + Specific Task + Expected Output**

---

## 2. Threat Investigation Prompts

### Definition

**Threat Investigation Prompts** are instructions given to an AI model to help analyze security alerts, suspicious activities, and potential cyber threats.

SOC analysts use these prompts to understand what happened, identify possible risks, and determine the next investigation steps.

### What can AI help investigate?

1. **Suspicious Login Activity:** Identifies unusual login behavior.
2. **Malware Alerts:** Helps analyze malware-related alerts.
3. **Phishing Attempts:** Examines suspicious emails and links.
4. **Unauthorized Access:** Helps investigate unexpected access.
5. **Network Threats:** Analyzes suspicious network activity.

### Example: Zero-Shot Prompting

```text
Investigate the following security alert:

Username: admin
Source IP: 185.XX.XX.10
Login Time: 03:15 AM
Status: Successful

Identify:
1. Why this activity might be suspicious.
2. Possible security risks.
3. Additional evidence needed.
4. Recommended investigation steps.
```

### Benefits

- Speeds up threat investigation.
- Helps identify suspicious indicators.
- Provides investigation suggestions.
- Reduces manual analysis.
- Helps analysts understand security alerts.

### Important Point

AI can assist with threat investigation, but its findings must be verified using actual security evidence and trusted security tools.

---

## 3. Log Analysis Prompts

### Definition

**Log Analysis Prompts** are instructions given to AI to examine system, network, and security logs to identify unusual activities, errors, and potential threats.

### What can AI help identify?

1. Failed login attempts.
2. Unusual login patterns.
3. Suspicious IP addresses.
4. Unauthorized access attempts.
5. Abnormal network activities.

### Example: Few-Shot Prompting

```text
Analyze login logs and classify the activity.

Example 1:
Activity: One successful login during normal working hours.
Classification: Normal

Example 2:
Activity: 50 failed login attempts within one minute.
Classification: Suspicious

Now analyze:

Activity: 20 failed login attempts followed by one successful login.

Provide the classification and explanation.
```

### Benefits

- Identifies unusual log patterns.
- Helps detect suspicious activities.
- Reduces manual log analysis.
- Makes large log data easier to understand.
- Helps prioritize investigations.

### Important Point

AI can help analyze logs, but analysts should verify findings using the original log data and additional evidence.

---

## 4. Incident Response Prompts

### Definition

**Incident Response Prompts** are instructions given to AI to help security analysts understand incidents and plan appropriate actions to contain, investigate, and recover from security incidents.

### What can AI help with?

1. Incident identification.
2. Threat containment.
3. Malware removal.
4. System recovery.
5. Incident documentation.

### Example: Step-by-Step Prompting

```text
Act as a SOC analyst.

A company has detected malware on an employee's computer.

Explain how to handle this incident step by step.

Follow these stages:
1. Identification
2. Containment
3. Eradication
4. Recovery
5. Lessons learned

Provide recommended actions for each stage.
```

### Benefits

- Helps plan incident response.
- Provides response recommendations.
- Reduces time spent preparing response plans.
- Helps organize incident handling.
- Supports incident documentation.

### Important Point

AI can recommend incident response actions, but analysts must verify and approve sensitive actions before execution.

---

## 5. Threat Hunting Prompts

### Definition

**Threat Hunting Prompts** are instructions given to AI to help security analysts search for hidden threats and suspicious activities that may not have been detected by existing security tools.

### What can AI help hunt for?

1. Suspicious network connections.
2. Unusual user activities.
3. Abnormal login behavior.
4. Possible malware communication.
5. Indicators of compromise (IOCs).

### Example: Structured Output Prompting

```text
Analyze the following network activity:

- Multiple connections to an unknown external IP.
- Unusual outbound traffic.
- Connections occurring outside normal business hours.

Provide the findings in this JSON format:

{
  "suspicious_activity": "",
  "possible_threats": "",
  "indicators": "",
  "additional_evidence_needed": "",
  "recommended_actions": ""
}
```

### Benefits

- Helps identify hidden threats.
- Supports proactive threat detection.
- Helps analyze suspicious patterns.
- Suggests additional investigation steps.
- Improves threat hunting efficiency.

### Important Point

Threat hunting uses AI as an assistant to identify suspicious patterns, but analysts must validate findings with actual security evidence.

---

## 6. Common Prompting Techniques

These are general techniques that can be used across different SOC tasks.

### 1. Zero-Shot Prompting

**Meaning:** Asking AI to perform a task without giving it any examples.

**Example:**

```text
Analyze the following security alert and identify whether it indicates suspicious activity.

Alert: Multiple failed login attempts followed by one successful login.
```

### 2. Few-Shot Prompting

**Meaning:** Giving AI a few examples before asking it to perform a similar task.

**Example:**

```text
Classify security activities as Suspicious or Normal.

Example 1:
Activity: One successful login during normal working hours.
Classification: Normal

Example 2:
Activity: 50 failed login attempts within one minute.
Classification: Suspicious

Now classify this activity:

Activity: 20 failed login attempts followed by one successful login.
```

### 3. Role-Based Prompting

**Meaning:** Assigning a specific role to AI so it responds from that perspective.

**Example:**

```text
Act as an experienced SOC analyst.

Analyze this security alert:
Multiple login attempts from an unfamiliar IP address.

Explain the possible risks and suggest investigation steps.
```

### 4. Chain-of-Thought / Step-by-Step Prompting

**Meaning:** Asking AI to break a complex task into smaller steps and provide a structured explanation.

**Example:**

```text
Analyze this security incident step by step.

Incident: An employee's computer has started communicating with an unknown external IP.

Follow these steps:
1. Identify the suspicious activity.
2. Explain possible causes.
3. Identify additional evidence needed.
4. Assess potential risks.
5. Recommend investigation steps.

Provide a concise explanation for each step.
```

### 5. Structured Output Prompting

**Meaning:** Asking AI to provide its response in a specific format, such as a table, JSON, or bullet points.

**Example:**

```text
Analyze the following security alert:

Alert: Multiple failed login attempts from an unknown IP.

Provide the result in this JSON format:

{
  "alert_type": "",
  "severity": "",
  "suspicious_activity": "",
  "possible_risk": "",
  "recommended_action": ""
}
```

---

## Quick Revision

| Technique | Main idea |
|---|---|
| Zero-Shot | Give instructions without examples |
| Few-Shot | Give examples before the task |
| Role-Based | Assign AI a specific role |
| Step-by-Step | Break a task into steps |
| Structured Output | Specify the response format |

### Final Key Point

The five prompting techniques are general methods. They can be combined and used across threat investigation, log analysis, incident response, and threat hunting.

**Good Prompt Engineering = Clear Instructions + Relevant Context + Appropriate Technique + Human Verification**
