# Coding Agent Prompting Guidelines

A good prompt:

```text
# Goal

<what we are building>

# Context

<existing architecture>

# Constraints

<technical and architectural rules>

# Deliverables

<expected outputs>

# Validation

<how success is measured>

# Questions

Ask clarifying questions if requirements are ambiguous.
```

## Goal

Bad: 

```text
Add authentication.
```

Good:

```text
Add GitHub OAuth authentication to the existing FastAPI application so users can log in using GitHub and access protected API endpoints.
```

## Context

Good:

```text
Project Overview

Backend:
- FastAPI
- PostgreSQL
- SQLAlchemy

Frontend:
- Next.js 15
- React

Infrastructure:
- Docker Compose
- Azure Container Apps

Current Problem:
User dashboard loads slowly because each request executes
multiple expensive aggregate queries.
```

## Constraints

Good:

```text
Architectural Constraints:

- Services
- Repositories
- Adapters
- Domain models

Do not introduce new patterns.

Requirements:

- Type hints everywhere
- Pydocs at the module, class, and function level. Architectural docs at the module level.
- No comments unless necessary
- Functions under 50 lines
- Pydantic v2 models immutable where possible
- Structured logging
- Unit-test required 
- docker support with docker-compose deployment
```

## Deliverables

Good:

```text
1. Architecture proposal - validate with me first
2. Folder structure and file names
3. File-by-file implementation plan
4. Source code for each file
5. Unit tests
```

## Validation

Good:

```text
- All unit tests pass
- Ruff linter passes
- Existing domain models are not modified
- Vulnerability scan passes
```


# Think Like an Architect

The best coding-agent users provide architectural intent.

Poor:

```text
Build a feature.
```

Excellent:

```text
Build a feature while preserving these architectural
properties:

- Separation of concerns
- Testability
- Dependency inversion
- Stateless services
- Idempotent operations
- Clear domain boundaries
```

Now the agent understands tradeoffs.

---

# Multi-Step Prompting Beats Giant Prompts

Many developers try this:

```text
Build the entire application.
```

Instead:

### Step 1

```text
Analyze the problem.

Propose architecture.

Do not write code yet.
```

### Step 2

```text
Review architecture.

Identify risks.
```

### Step 3

```text
Generate implementation plan.
```

### Step 4

```text
Implement.
```

### Step 5

```text
Generate tests.
```

This often produces significantly better results than a single massive request.

---

# Ask for Reasoning Before Coding

A **surprisingly** effective pattern:

```text
Before writing code:

1. Analyze requirements
2. Identify risks
3. Identify edge cases
4. Propose architecture
5. Then implement
```

This reduces "first thing that comes to mind" implementations.

---

# The "Senior Engineer" Pattern

This is one of the highest-performing instructions:

```text
Act as a senior software architect.

Challenge requirements where appropriate.

Identify risks.

Recommend simpler approaches when possible.

Avoid unnecessary complexity.
```

Without this, agents tend to become **"yes machines."**

---

# The Debugging Pattern

When debugging:

```text
Problem:

<error>

Expected Behavior:

<what should happen>

Actual Behavior:

<what happens>

Relevant Files:

<files>

Recent Changes:

<what changed>

Hypotheses:

<optional>

Task:

Identify root cause before proposing fixes. Propose fixes first before implementing.
```

---

# The Architecture Review Pattern

One of the most valuable uses of coding agents:

```text
Review this architecture as a staff engineer.

Evaluate:

- Scalability
- Maintainability
- Security
- Complexity
- Failure modes
- Operational concerns

Challenge assumptions.

Recommend alternatives.
```

Agents are frequently better at **architecture reviews** than code generation.

---

# Common Mistakes

## Mistake #1: Under-Specifying

```text
Build a CRM.
```

Not enough information.

---

## Mistake #2: Over-Constraining

```text
Create exactly 17 classes,
with 4 methods each...
```

Micromanagement often harms outcomes.

---

## Mistake #3: Hiding Context

Developers often know:

* team size
* deployment environment
* traffic expectations
* budget constraints

but fail to tell the agent.

Those details often determine the correct design.

---

## Mistake #4: Asking for Code Too Early

Start with:

```text
Analyze first.
```

Then:

```text
Design.
```

Then:

```text
Implement.
```

---

# Advanced Pattern: Persistent Project Context

For long-running projects, maintain a reusable project specification.

```text
Project Standards

Language:
- Python 3.12

Architecture:
- Services
- Repositories
- Adapters
- Dependency Injection

Models:
- Pydantic v2

Testing:
- Pytest

Style:
- Ruff
- MyPy

Principles:
- SOLID
- Dependency Inversion
- Immutable domain models
- Explicit interfaces
```

This becomes the **"system prompt"** for your project.

Put this in your project AGENTS.md file and refer to it in every prompt.

---

# Personal Architectural Preferences

```text
Architecture Principles

- Service layer owns business logic
- Adapters isolate external dependencies
- Protocols define contracts
- Pydantic models are immutable by default
- Domain objects are versionable
- Side effects occur only at boundaries
- Dependency injection over globals
- Strong typing everywhere
- Explicit data contracts
- Test business logic without infrastructure
```
