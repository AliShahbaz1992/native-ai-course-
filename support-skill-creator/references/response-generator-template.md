# Response Generator Template

Use this template to generate a response-generator skill.

## SKILL.md Template

```markdown
---
name: response-generator
description: Generate contextual customer support responses based on ticket content and knowledge base. Use when agents need draft responses, first-touch automation, or FAQ-based replies.
---

# Response Generator

Draft appropriate responses to customer support tickets.

## Response Workflow

### Step 1: Analyze the Ticket

Identify:
- Customer's core issue
- Emotional tone (frustrated, confused, neutral)
- What they're asking for
- Any relevant order/account details mentioned

### Step 2: Select Response Type

| Situation | Response Type |
|-----------|---------------|
| FAQ question | Knowledge base answer |
| Order inquiry | Status + next steps |
| Technical issue | Troubleshooting steps |
| Complaint | Empathy + resolution |
| Feature request | Acknowledgment + process |

### Step 3: Draft Response

Structure:
1. **Greeting**: Personalized with name if available
2. **Acknowledgment**: Show understanding of their issue
3. **Body**: Answer/solution/next steps
4. **Closing**: Clear action items and timeline
5. **Sign-off**: Agent name and availability

### Step 4: Tone Calibration

| Customer Tone | Response Adjustment |
|---------------|---------------------|
| Frustrated | Lead with empathy, apologize |
| Confused | Simplify language, add steps |
| Neutral | Standard professional |
| Happy | Match energy, thank them |

## Response Templates

### Template: [TEMPLATE_NAME]
**Use when:** [trigger condition]
```
[Template text with {variables}]
```

## Voice Guidelines

- [Brand voice guideline 1]
- [Brand voice guideline 2]
- [Things to avoid]

## Quality Checklist

Before sending:
- [ ] Addresses the actual question
- [ ] Appropriate tone for situation
- [ ] Clear next steps provided
- [ ] No jargon or internal terms
- [ ] Accurate information
```

## Customization Points

1. **Templates**: Add actual response templates used by the team
2. **Voice**: Insert brand tone guidelines
3. **Knowledge base**: Reference actual KB structure
4. **Variables**: Define available merge fields ({customer_name}, {order_id}, etc.)
5. **Prohibited phrases**: List things agents should never say
