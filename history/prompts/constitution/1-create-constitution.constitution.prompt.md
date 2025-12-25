---
id: 1
title: Create Constitution
stage: constitution
date: 2025-12-23
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: master
user:
command: /sp.constitution
labels: ["constitution", "setup", "project"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
 - history/prompts/constitution/1-create-constitution.constitution.prompt.md
tests:
---
## Prompt

```
/sp.constitution

Project: AI/Spec-Driven Book with Embedded RAG Chatbot

Core principles:
- Spec-first workflow using Spec-Kit Plus
- Technical accuracy from official sources
- Clear, developer-focused writing
- Reproducible setup and deployment

Key standards:
- Book written with Docusaurus and deployed on GitHub Pages
- RAG chatbot grounded only in book content or user-selected text
- Stack: OpenAI Agents/ChatKit, FastAPI, Neon Postgres, Qdrant Cloud
- Runnable, well-documented code

Constraints:
- GitHub-based source control
- No hallucinated responses
- End-to-end reproducibility

Success criteria:
- Live book on GitHub Pages
- Fully functional embedded RAG chatbot
- All specs implemented via Spec-Kit Plus
```

## Response snapshot

I've successfully updated the project constitution based on your requirements for the AI/Spec-Driven Book with Embedded RAG Chatbot project. Here's the final summary:

## Summary

**New Version**: 1.0.0 (initial version)
**Bump Rationale**: This is the initial constitution for the project, establishing the core principles and governance structure based on your requirements.

**Files Updated**:
- `.specify/memory/constitution.md` - Contains the complete constitution with all project principles

**Constitution Content**:
- **Core Principles**: 6 key principles covering spec-first workflow, technical accuracy, developer-focused writing, reproducible setup, end-to-end reproducibility, and GitHub-based source control
- **Technology Stack Standards**: Defines the tech stack including Docusaurus, GitHub Pages, OpenAI Agents/ChatKit, FastAPI, Neon Postgres, and Qdrant Cloud
- **Development Workflow**: Outlines the spec-first approach using Spec-Kit Plus tools
- **Governance**: Establishes rules for constitution adherence and amendments

**Suggested Commit Message**: `docs: add constitution for AI/Spec-Driven Book with Embedded RAG Chatbot project`

The constitution aligns with all your specified requirements and principles, and I've verified consistency with the existing template structure. The file is now ready for use in your Spec-Kit Plus workflow.

## Outcome

- ✅ Impact: Created initial project constitution file with all required principles
- 🧪 Tests: No tests required for constitution creation
- 📁 Files: Updated .specify/memory/constitution.md and created PHR record
- 🔁 Next prompts: Ready to proceed with spec creation using /sp.spec
- 🧠 Reflection: Constitution successfully created based on user requirements with appropriate structure and content

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): PASS - Constitution properly created with all required elements
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Proceed with feature specification using /sp.spec