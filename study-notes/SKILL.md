---
name: study-notes
description: Transform any topic or concept into structured study notes with key sections, definitions, practical examples, and flashcard suggestions. Use when the user requests study notes, learning materials, educational summaries, or wants to understand a topic in a structured way.
---

# Study Notes Generator

Transform any topic or concept into comprehensive, structured study notes designed for effective learning and retention.

## Workflow

### 1. Analyze the Topic

Understand the scope and depth of the topic provided. Identify the most important sub-concepts that should be covered.

### 2. Break Into 5-7 Key Sections

Divide the topic into 5-7 logical sections that progressively build understanding. Each section should focus on a distinct aspect or subtopic.

**Section naming guidelines:**
- Use clear, descriptive titles
- Order sections from foundational to advanced
- Ensure logical flow between sections

### 3. Structure Each Section

For every section, include:

**Definition**
- Clear, concise explanation of the concept
- 1-2 sentences that capture the essence

**Key Points** (3-4 bullet points)
- Essential facts, principles, or characteristics
- Focus on what learners must remember
- Use concise, memorable phrasing

**Practical Examples**
- 1-2 concrete, real-world examples
- Make examples relatable and clear
- Show how the concept applies in practice

### 4. Create a Connecting Summary

Write a summary paragraph (3-5 sentences) that:
- Synthesizes all sections
- Shows how concepts relate to each other
- Reinforces the big picture
- Highlights practical applications

### 5. Flag Critical Concepts for Flashcards

Identify 5-8 critical concepts that would make excellent flashcards:
- Mark with "FLASHCARD:" prefix
- Choose concepts that are:
  - Essential to understanding
  - Commonly tested or applied
  - Easy to format as Q&A
- Provide the question/answer format

## Output Format

```markdown
# [Topic Name]

## Section 1: [Section Title]

**Definition:** [Clear explanation]

**Key Points:**
- [Point 1]
- [Point 2]
- [Point 3]
- [Point 4]

**Examples:**
- [Example 1 with context]
- [Example 2 with context]

## Section 2: [Section Title]

[Repeat structure...]

---

## Summary

[Connecting paragraph that synthesizes all sections and shows relationships]

---

## Flashcard Suggestions

FLASHCARD: [Concept 1]
- Q: [Question]
- A: [Answer]

FLASHCARD: [Concept 2]
- Q: [Question]
- A: [Answer]

[Continue for 5-8 critical concepts...]
```

## Best Practices

- **Clarity:** Use simple, direct language appropriate for the target learning level
- **Consistency:** Maintain the same structure across all sections
- **Depth:** Match detail level to the topic's complexity and user's needs
- **Examples:** Choose examples that connect to everyday experience when possible
- **Connections:** Explicitly show relationships between sections in the summary
