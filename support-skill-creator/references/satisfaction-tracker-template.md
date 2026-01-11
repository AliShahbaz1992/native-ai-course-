# Satisfaction Tracker Template

Use this template to generate a satisfaction-tracker skill.

## SKILL.md Template

```markdown
---
name: satisfaction-tracker
description: Analyze customer sentiment and predict satisfaction outcomes throughout support interactions. Use for real-time sentiment monitoring, CSAT prediction, churn risk identification, and quality assurance.
---

# Satisfaction Tracker

Monitor and predict customer satisfaction throughout support interactions.

## Tracking Workflow

### Step 1: Baseline Assessment

On ticket open, assess:
- Initial sentiment (positive/neutral/negative)
- Customer history (previous CSAT scores, tenure)
- Issue severity (how upset should they be?)

### Step 2: Track Sentiment Changes

Monitor throughout interaction:

| Signal | Sentiment Impact |
|--------|------------------|
| "thank you", "appreciate" | +Positive |
| "still not working", "again" | +Negative |
| Quick resolution | +Positive |
| Multiple transfers | +Negative |
| [Custom signals] | [Impact] |

### Step 3: Calculate Satisfaction Score

```
Components:
- Current sentiment: 0-40 points
- Resolution quality: 0-30 points
- Effort required: 0-20 points
- Response time vs SLA: 0-10 points

Predicted CSAT:
- 80+: Likely satisfied (4-5 stars)
- 60-79: Neutral (3 stars)
- <60: At risk (1-2 stars)
```

### Step 4: Output Assessment

Format:
- **Current Sentiment:** [positive/neutral/negative]
- **Predicted CSAT:** [1-5 score]
- **Confidence:** [high/medium/low]
- **Risk Level:** [low/medium/high]
- **Key Factors:** [what's driving the score]
- **Recovery Actions:** [if at-risk, suggested interventions]

## Sentiment Indicators

### Positive Signals
- Gratitude expressions
- Cooperative language
- Patience indicators
- Compliments

### Negative Signals
- Frustration markers
- Impatience indicators
- Comparison to competitors
- Escalation language

## Recovery Playbook

| Risk Level | Intervention |
|------------|--------------|
| High | [immediate action] |
| Medium | [proactive step] |
| Low | [standard follow-up] |

## Reporting Metrics

Track over time:
- Average sentiment by category
- CSAT prediction accuracy
- Recovery success rate
- Trends by agent/team
```

## Customization Points

1. **Signals**: Add product-specific satisfaction indicators
2. **Scoring weights**: Adjust based on what matters most
3. **Thresholds**: Calibrate to historical CSAT data
4. **Recovery actions**: Define actual intervention options
5. **Reporting**: Match existing QA metrics
