# Ticket Classifier Template

Use this template to generate a ticket-classifier skill.

## SKILL.md Template

```markdown
---
name: ticket-classifier
description: Classify customer support tickets by category, urgency, and routing department. Use when tickets arrive and need automated triage, prioritization, or assignment to the correct team.
---

# Ticket Classifier

Automatically categorize and route incoming support tickets.

## Classification Workflow

### Step 1: Extract Ticket Information

From the ticket, identify:
- Subject line
- Message body
- Customer metadata (account type, history)
- Channel source (email, chat, social)

### Step 2: Classify Category

Assign ONE primary category:

| Category | Keywords/Patterns | Route To |
|----------|-------------------|----------|
| [CATEGORY_1] | [keywords] | [team] |
| [CATEGORY_2] | [keywords] | [team] |
| [CATEGORY_3] | [keywords] | [team] |

### Step 3: Assign Urgency

| Level | Criteria | SLA |
|-------|----------|-----|
| Critical | [criteria] | [time] |
| High | [criteria] | [time] |
| Medium | [criteria] | [time] |
| Low | [criteria] | [time] |

### Step 4: Output Classification

Format:
- **Category:** [selected category]
- **Urgency:** [level]
- **Route To:** [team/queue]
- **Confidence:** [high/medium/low]
- **Reasoning:** [brief explanation]

## Classification Rules

[Add business-specific classification rules]

## Edge Cases

- Multi-category tickets: Choose primary, note secondary
- Unclear tickets: Flag for human review
- New patterns: Log for category expansion
```

## Customization Points

1. **Categories**: Replace placeholders with actual business categories
2. **Routing**: Map categories to actual team names/queues
3. **SLAs**: Insert actual response time requirements
4. **Keywords**: Add product-specific terminology
5. **Urgency criteria**: Define what makes tickets critical for this business
