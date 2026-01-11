# Escalation Detector Template

Use this template to generate an escalation-detector skill.

## SKILL.md Template

```markdown
---
name: escalation-detector
description: Identify support tickets requiring immediate human attention or supervisor escalation. Use to flag angry customers, complex issues, VIPs, legal risks, or situations beyond standard agent authority.
---

# Escalation Detector

Detect tickets requiring escalation to senior agents or management.

## Detection Workflow

### Step 1: Scan for Escalation Signals

Check ticket for:
- Language indicators
- Customer attributes
- Issue complexity
- Interaction history

### Step 2: Evaluate Against Triggers

| Trigger Category | Signals | Priority |
|------------------|---------|----------|
| **Anger/Frustration** | Profanity, ALL CAPS, threats, repeated "!" | High |
| **Legal Risk** | "lawyer", "sue", "attorney", "legal action" | Critical |
| **VIP Customer** | [VIP criteria - revenue, account type] | High |
| **Repeat Contact** | 3+ contacts on same issue | Medium |
| **Complex Issue** | Multiple systems affected, cross-department | Medium |
| **Churn Risk** | "cancel", "competitor", "leaving" | High |

### Step 3: Calculate Escalation Score

```
Score components:
- Sentiment severity: 0-40 points
- Customer value: 0-20 points
- Issue complexity: 0-20 points
- Interaction history: 0-20 points

Thresholds:
- 70+: Immediate escalation
- 50-69: Supervisor review
- 30-49: Monitor closely
- <30: Standard handling
```

### Step 4: Output Decision

Format:
- **Escalate:** Yes/No
- **Priority:** Critical/High/Medium
- **Reason:** [primary trigger]
- **Score:** [calculated score]
- **Route To:** [escalation path]
- **Recommended Action:** [suggested next step]

## Escalation Paths

| Scenario | Escalate To |
|----------|-------------|
| [Scenario 1] | [Team/Person] |
| [Scenario 2] | [Team/Person] |

## Override Rules

- Always escalate: [list of always-escalate conditions]
- Never auto-escalate: [exceptions requiring human judgment]
```

## Customization Points

1. **Triggers**: Adjust signals to match actual escalation criteria
2. **VIP criteria**: Define what makes a customer high-value
3. **Thresholds**: Calibrate scores to business sensitivity
4. **Escalation paths**: Map to actual org structure
5. **Keywords**: Add industry-specific warning phrases
