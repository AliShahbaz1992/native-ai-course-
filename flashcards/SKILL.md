---
name: flashcards
description: Transform study notes into spaced repetition flashcards with difficulty levels. Use when the user wants to create flashcards from notes, generate review cards, prepare for exams, or convert learning material into Q&A format for memorization.
---

# Flashcard Generator

Transform study notes into effective flashcards optimized for spaced repetition learning.

## Workflow

### 1. Analyze Study Notes for Key Concepts

Scan the provided study notes to identify:
- Core definitions and terminology
- Important relationships and processes
- Application scenarios and examples
- Synthesis opportunities (connecting multiple concepts)

### 2. Generate 5 Flashcards by Difficulty

Create exactly 5 flashcards distributed across difficulty levels:

**Easy (2 cards)** - Definition-level
- Test recall of basic facts, terms, or definitions
- Single concept per card
- Direct question with straightforward answer

**Medium (2 cards)** - Application-level
- Test ability to apply concepts to scenarios
- May require connecting 2 concepts
- "How would you..." or "What happens when..." questions

**Hard (1 card)** - Synthesis-level
- Test ability to integrate multiple concepts
- Requires analysis or comparison
- "Compare and contrast..." or "Explain why..." questions

### 3. Structure Each Flashcard

For every flashcard, include:

**Front (Question)**
- Clear, specific question
- Focused on one testable point
- No hints in the question itself

**Back (Answer)**
- Concise but complete answer
- Key terms in bold
- Maximum 2-3 sentences

### 4. Format for Spaced Repetition

Include metadata for SRS tools:
- Difficulty tag: [EASY], [MEDIUM], [HARD]
- Topic tag for categorization
- Unique card ID

### 5. Flag Critical Knowledge

Identify concepts that appear in multiple cards:
- Mark with "CRITICAL:" prefix
- List which card IDs reference this concept
- These are high-priority review items

## Output Format

```markdown
# Flashcards: [Topic Name]

## Card Distribution
- Easy: 2 cards (definition-level)
- Medium: 2 cards (application-level)
- Hard: 1 card (synthesis-level)

---

### Card 1 [EASY]
**ID:** FC-001
**Topic:** [topic tag]

**Front:** [Question]

**Back:** [Answer with **key terms** bolded]

---

### Card 2 [EASY]
**ID:** FC-002
**Topic:** [topic tag]

**Front:** [Question]

**Back:** [Answer]

---

### Card 3 [MEDIUM]
**ID:** FC-003
**Topic:** [topic tag]

**Front:** [Question]

**Back:** [Answer]

---

### Card 4 [MEDIUM]
**ID:** FC-004
**Topic:** [topic tag]

**Front:** [Question]

**Back:** [Answer]

---

### Card 5 [HARD]
**ID:** FC-005
**Topic:** [topic tag]

**Front:** [Question]

**Back:** [Answer]

---

## Critical Knowledge Map

CRITICAL: [Concept 1]
- Appears in: FC-001, FC-003, FC-005
- Priority: High

CRITICAL: [Concept 2]
- Appears in: FC-002, FC-004
- Priority: High

[List all concepts appearing in 2+ cards]
```

## Difficulty Guidelines

**Easy cards should:**
- Ask "What is...?" or "Define..."
- Have one-sentence answers
- Test terminology recall

**Medium cards should:**
- Ask "How does...?" or "When would you...?"
- Require explanation, not just recall
- Connect concept to use case

**Hard cards should:**
- Ask "Why...?" or "Compare..."
- Require synthesizing information
- Test deeper understanding

## Best Practices

- **Atomic:** One concept per card (except hard synthesis cards)
- **Active recall:** Questions should require retrieval, not recognition
- **No hints:** Front should not give away the answer
- **Reversible:** Consider if card works both directions
- **Concrete:** Use specific examples in application questions
