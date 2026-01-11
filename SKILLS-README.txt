SKILLS REFERENCE GUIDE
======================

This document provides an overview of all available Claude Code skills in this project.

OVERVIEW
--------

Skills are specialized workflows that Claude Code can execute to perform structured tasks. This project includes two categories of skills:

1. Learning Skills - For educational content generation (chainable)
2. Meta-Skills - For creating other skills


LEARNING SKILLS
===============

These three skills are designed to work together in a chain for comprehensive learning experiences.


study-notes
-----------

Purpose: Transform any topic into structured study notes with key sections, definitions, practical examples, and flashcard suggestions.

Trigger phrases:
- "Create study notes for..."
- "Generate learning materials about..."
- "Summarize [topic] for studying"

Output includes:
- 5-7 logical sections with progressive complexity
- Definition, key points, and examples for each section
- Connecting summary showing relationships
- 5-8 flagged concepts for flashcard creation

Usage:
  /study-notes Machine Learning Fundamentals


flashcards
----------

Purpose: Transform study notes into spaced repetition flashcards with difficulty levels.

Trigger phrases:
- "Create flashcards from these notes"
- "Generate review cards for..."
- "Convert to Q&A format for memorization"

Output includes:
- 5 flashcards distributed by difficulty:
  - 2 Easy (definition-level)
  - 2 Medium (application-level)
  - 1 Hard (synthesis-level)
- Unique card IDs and topic tags
- Critical knowledge map showing concept frequency

Usage:
  /flashcards [paste study notes or topic]


quiz
----

Purpose: Generate assessment quizzes from study notes with multiple question types, answer keys, and learning gap analysis.

Trigger phrases:
- "Create a quiz about..."
- "Test my knowledge of..."
- "Generate practice questions for..."

Output includes:
- 5 questions by type:
  - 2 Multiple Choice (concept testing)
  - 2 Short Answer (application testing)
  - 1 Essay (synthesis testing)
- Complete answer key with explanations
- Gap analysis guide for incorrect answers
- Performance-based review plan

Usage:
  /quiz [paste study notes or topic]


RECOMMENDED SKILL CHAIN
=======================

For comprehensive learning, use skills in this order:

                    +----------------+
                    |  study-notes   |
                    +-------+--------+
                            |
              +-------------+-------------+
              |                           |
              v                           v
      +----------------+          +----------------+
      |   flashcards   |          |      quiz      |
      +----------------+          +----------------+

Example workflow:

  Step 1: Generate structured notes
  /study-notes Photosynthesis

  Step 2: Create flashcards and quiz (can run in parallel)
  /flashcards [output from step 1]
  /quiz [output from step 1]


META-SKILLS
===========


support-skill-creator
---------------------

Purpose: Generate specialized skills for customer support systems. This meta-skill creates production-ready templates for support automation.

Trigger phrases:
- "Create support skills for..."
- "Build a ticket classifier for..."
- "Generate customer support automation"

Available skill templates:

  Skill                  Purpose
  ---------------------  ------------------------------------------------
  ticket-classifier      Categorize tickets by type, urgency, department
  response-generator     Draft contextual responses to inquiries
  escalation-detector    Identify tickets requiring human intervention
  satisfaction-tracker   Analyze sentiment and predict satisfaction

Usage:

  Generate all support skills:
  /support-skill-creator Create a complete customer support skill suite for Acme Corp handling software products via email and chat.

  Generate single skill:
  /support-skill-creator Create a ticket-classifier with categories: Billing, Technical, Account, Shipping

Customization options:
- Categories/Labels matching business taxonomy
- Tone aligned with brand voice
- Escalation thresholds per business rules
- Real (anonymized) ticket examples
- Integration points with existing CRM/helpdesk


QUICK REFERENCE
===============

  Skill                  Input                  Output                              Best For
  ---------------------  ---------------------  ----------------------------------  -------------------------
  study-notes            Topic name             5-7 structured sections             Starting a learning session
  flashcards             Notes or topic         5 cards (2 easy, 2 medium, 1 hard)  Spaced repetition review
  quiz                   Notes or topic         5 questions + answer key            Self-assessment
  support-skill-creator  Business requirements  1-4 support skills                  Building support automation


FILE LOCATIONS
==============

  Native AI Course/
  |-- study-notes/
  |   +-- SKILL.md
  |-- flashcards/
  |   +-- SKILL.md
  |-- quiz/
  |   +-- SKILL.md
  +-- support-skill-creator/
      |-- SKILL.md
      +-- references/
          |-- ticket-classifier-template.md
          |-- response-generator-template.md
          |-- escalation-detector-template.md
          +-- satisfaction-tracker-template.md
