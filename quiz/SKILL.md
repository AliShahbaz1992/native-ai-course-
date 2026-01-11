---
name: quiz
description: Generate assessment quizzes from study notes with multiple question types, answer keys, and learning gap analysis. Use when the user wants to create a quiz, test their knowledge, generate practice questions, or assess understanding of study material.
---

# Quiz Generator

Generate comprehensive assessment quizzes from study notes with varied question types and diagnostic feedback.

## Workflow

### 1. Extract Key Concepts from Study Notes

Analyze the provided study notes to identify:
- Core definitions and terminology (for multiple choice)
- Processes and applications (for short answer)
- Relationships and broader themes (for essay)
- Map concepts to their source sections

### 2. Generate 5 Quiz Questions

Create exactly 5 questions distributed by type:

**Multiple Choice (2 questions)** - Concept testing
- 4 options (A, B, C, D)
- One clearly correct answer
- Plausible distractors based on common misconceptions
- Tests factual recall and concept recognition

**Short Answer (2 questions)** - Application testing
- Requires 2-3 sentence response
- Tests ability to explain or apply concepts
- Clear scope for what answer should include

**Essay (1 question)** - Synthesis testing
- Requires paragraph response
- Connects multiple concepts
- Tests deeper understanding and analysis

### 3. Create Answer Key with Explanations

For each question provide:
- Correct answer
- Explanation of why it's correct
- For multiple choice: why each distractor is wrong
- Key points that should appear in short answer/essay

### 4. Identify Understanding Gaps

For each question, specify:
- What incorrect answer patterns indicate
- Common misconceptions revealed by specific wrong answers
- Severity of gap (foundational vs. advanced)

### 5. Map to Study Notes Sections

Link each question to source material:
- Reference specific section numbers/titles
- Provide review recommendations based on performance
- Suggest prerequisite concepts if gaps are foundational

## Output Format

```markdown
# Quiz: [Topic Name]

## Instructions
- Multiple Choice: Select the best answer
- Short Answer: Respond in 2-3 sentences
- Essay: Write a paragraph (4-6 sentences)

---

## Questions

### Q1 [MULTIPLE CHOICE] - Concept
**Source Section:** [Section name/number]

[Question text]

A) [Option A]
B) [Option B]
C) [Option C]
D) [Option D]

---

### Q2 [MULTIPLE CHOICE] - Concept
**Source Section:** [Section name/number]

[Question text]

A) [Option A]
B) [Option B]
C) [Option C]
D) [Option D]

---

### Q3 [SHORT ANSWER] - Application
**Source Section:** [Section name/number]

[Question text]

---

### Q4 [SHORT ANSWER] - Application
**Source Section:** [Section name/number]

[Question text]

---

### Q5 [ESSAY] - Synthesis
**Source Sections:** [Multiple section names/numbers]

[Question text]

---

## Answer Key

### Q1 Answer
**Correct:** [Letter]
**Explanation:** [Why this is correct]

**Why other options are wrong:**
- A) [If wrong: explanation]
- B) [If wrong: explanation]
- C) [If wrong: explanation]
- D) [If wrong: explanation]

### Q2 Answer
**Correct:** [Letter]
**Explanation:** [Why this is correct]

**Why other options are wrong:**
- [Same format as Q1]

### Q3 Answer
**Key points to include:**
- [Point 1]
- [Point 2]
- [Point 3]

**Sample response:** [Model answer]

### Q4 Answer
**Key points to include:**
- [Point 1]
- [Point 2]
- [Point 3]

**Sample response:** [Model answer]

### Q5 Answer
**Key points to include:**
- [Point 1]
- [Point 2]
- [Point 3]
- [Point 4]

**Sample response:** [Model answer demonstrating synthesis]

---

## Gap Analysis Guide

### Q1 - If answered incorrectly
**Gap indicated:** [What this reveals about understanding]
**Misconception:** [Common wrong thinking pattern]
**Review:** [Specific section to revisit]
**Severity:** [Foundational/Intermediate/Advanced]

### Q2 - If answered incorrectly
**Gap indicated:** [What this reveals]
**Misconception:** [Wrong thinking pattern]
**Review:** [Section to revisit]
**Severity:** [Level]

### Q3 - If answer is incomplete
**Missing concept:** [What was likely missed]
**Review:** [Section to revisit]
**Prerequisite check:** [Earlier concept to verify]

### Q4 - If answer is incomplete
**Missing concept:** [What was likely missed]
**Review:** [Section to revisit]
**Prerequisite check:** [Earlier concept to verify]

### Q5 - If answer lacks depth
**Gap indicated:** [What synthesis is missing]
**Review:** [Sections to revisit for connections]
**Suggestion:** [How to build synthesis skills]

---

## Performance-Based Review Plan

**If Q1-Q2 wrong:** Review foundational definitions in [Sections]
**If Q3-Q4 weak:** Practice application with [Sections]
**If Q5 incomplete:** Focus on connecting [Section X] with [Section Y]

**Recommended study order for gaps:**
1. [First priority section]
2. [Second priority section]
3. [Third priority section]
```

## Question Design Guidelines

**Multiple Choice:**
- Stem should be a complete question
- All options grammatically consistent
- Avoid "all of the above" or "none of the above"
- Distractors should reflect real misconceptions

**Short Answer:**
- Specific enough to have clear correct elements
- Open enough to allow varied phrasing
- Include action verb (explain, describe, identify)

**Essay:**
- Require integration of multiple concepts
- Allow for reasoned argument
- Have clear criteria for complete answer

## Best Practices

- **Alignment:** Each question maps to specific learning objectives
- **Balance:** Mix recall, application, and synthesis
- **Clarity:** Unambiguous wording in questions
- **Diagnostic:** Wrong answers reveal specific gaps
- **Actionable:** Gap analysis leads to concrete review steps
