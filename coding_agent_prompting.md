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


