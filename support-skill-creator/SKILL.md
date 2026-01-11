---
name: support-skill-creator
description: Specialized skill-creator for building customer support AI systems. Use when creating skills for ticket classification, response generation, escalation detection, satisfaction tracking, or any customer support automation. Generates production-ready skill templates tailored to support operations.
---

# Customer Support Skill Creator

Create specialized skills for customer support systems. This meta-skill generates four core support skills and customizes them to specific business needs.

## Support Skill Catalog

| Skill | Purpose | Use When |
|-------|---------|----------|
| **ticket-classifier** | Categorize incoming tickets by type, urgency, department | Routing tickets, prioritization, reporting |
| **response-generator** | Draft contextual responses to customer inquiries | First response, FAQ answers, templated replies |
| **escalation-detector** | Identify tickets requiring human intervention | Angry customers, complex issues, VIPs |
| **satisfaction-tracker** | Analyze sentiment and predict satisfaction | Post-resolution surveys, churn risk, quality monitoring |

## Workflow

### Step 1: Analyze Support Requirements

Gather information about the support operation:

```
Questions to ask:
- What channels? (email, chat, phone, social)
- What products/services are supported?
- What are the main ticket categories?
- What triggers escalation currently?
- What tone/voice guidelines exist?
- What SLAs must be met?
```

### Step 2: Select Skills to Generate

Based on requirements, select which skills to create:

| Need | Skill to Generate |
|------|-------------------|
| "Route tickets to right team" | ticket-classifier |
| "Speed up agent responses" | response-generator |
| "Don't miss upset customers" | escalation-detector |
| "Track customer happiness" | satisfaction-tracker |

### Step 3: Generate Selected Skills

For each selected skill, read the corresponding template from `references/` and customize:

- **ticket-classifier**: See [references/ticket-classifier-template.md](references/ticket-classifier-template.md)
- **response-generator**: See [references/response-generator-template.md](references/response-generator-template.md)
- **escalation-detector**: See [references/escalation-detector-template.md](references/escalation-detector-template.md)
- **satisfaction-tracker**: See [references/satisfaction-tracker-template.md](references/satisfaction-tracker-template.md)

### Step 4: Customize for Business Context

For each generated skill, customize:

1. **Categories/Labels**: Match actual business taxonomy
2. **Tone**: Align with brand voice guidelines
3. **Thresholds**: Set escalation triggers to business rules
4. **Examples**: Use real (anonymized) ticket samples
5. **Integration points**: Match existing systems (CRM, helpdesk)

### Step 5: Output Generated Skills

Create each skill with:
- SKILL.md with customized workflow
- Any needed reference files
- Ready for packaging with skill-creator scripts

## Quick Generation Commands

Generate all 4 skills at once:
```
Create a complete customer support skill suite for [COMPANY] that handles [PRODUCTS/SERVICES] via [CHANNELS].
```

Generate single skill:
```
Create a ticket-classifier skill for [COMPANY] with categories: [CAT1, CAT2, CAT3...]
```

## Domain Knowledge: Customer Support Patterns

### Common Ticket Categories
- Billing/Payment
- Technical Support
- Account Management
- Product Questions
- Shipping/Delivery
- Returns/Refunds
- Complaints
- Feature Requests

### Escalation Triggers
- Profanity or aggressive language
- Legal threats or mentions
- Multiple contacts on same issue
- VIP/high-value customer flag
- Unresolved after N responses
- Negative sentiment score below threshold

### Response Quality Markers
- Acknowledges customer's issue
- Provides clear next steps
- Sets expectations for resolution
- Maintains appropriate tone
- Includes relevant knowledge base links

### Satisfaction Indicators
- Response time vs SLA
- Number of touches to resolution
- Customer effort score
- Sentiment trajectory (improving/declining)
- Reopened ticket rate
