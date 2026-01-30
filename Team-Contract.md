# Team Engineering Contract

This document defines how we work together as a team.  
Its goal is to ensure **clarity, quality, and collaboration** while keeping processes simple and effective.

---

## 1. Core Principles

- We prioritize **code quality over speed**.
- We communicate early and clearly.
- We respect each other’s time and feedback.
- We leave the codebase better than we found it.
- If something is unclear, we document it.

---

## 2. Git Branching Strategy

We use a **simple and effective branching model**, suitable for small teams.

### Branches

- `main` → Production-ready code
- `develop` → Integration branch
- `feature/<feature-name>` → New features
- `fix/<fix-name>` → Bug fixes

### Rules

- ❌ No direct pushes to `main`
- ✅ All changes go through Pull Requests
- ✅ `develop` is the default target branch for PRs

---

## 3. Pull Request Workflow

Even in a small team, **Pull Requests are mandatory**.

### Pull Request Rules

- Every change must be submitted via a PR
- Minimum **1 reviewer** required
- Author is responsible for:
  - Clear description
  - Linking related issues
  - Addressing feedback

### Pull Request Checklist

Before requesting a review, ensure:

- [ ] The project builds successfully
- [ ] Code follows team standards and conventions
- [ ] No existing functionality is broken
- [ ] Tests are added or updated when applicable

---

## 4. Issues and Work Organization

### Issues

All work starts with an **Issue**.

We use issue templates for:

- **Bug**
- **Feature**
- **Improvement**

#### Issue Structure

Each issue should include:

- **Description**  
  What problem are we solving or what are we building?

- **Acceptance Criteria**  
  Clear conditions to consider the issue done.

- **Technical Notes**  
  Implementation hints, constraints, or dependencies.

---

## 5. Project Board (Kanban)

We use a **GitHub Project Board** to visualize work.

### Columns

- **Backlog** → Approved but not started
- **In Progress** → Actively being worked on
- **In Review** → PR opened and under review
- **Done** → Merged and completed

### Rules

- Every issue must be in the board
- Tasks should move across columns as work progresses
- Avoid working on tasks not visible on the board

---

## 6. Task Ownership & Responsibility

- Each issue has **one clear owner**
- Ownership means:
  - Driving the task to completion
  - Communicating blockers
  - Keeping the issue updated

Helping is encouraged, but ownership is explicit.

---

## 7. Automation & Continuous Integration

We rely on **free GitHub Actions** to maintain quality.

### Minimum CI Requirements

Every PR should trigger:

- **Build**
- **Lint**
- **Tests**

#### Examples

- Flutter: `flutter analyze`
- Web: `npm run lint`
- Android: `./gradlew build`

CI failures must be fixed before merging.

---

## 8. Code Quality & Standards

- Follow existing project conventions
- Prefer clarity over cleverness
- Small, focused commits
- Meaningful commit messages

If a rule is unclear, propose improvements.

---

## 9. Team Culture

- Reviews are about the **code**, not the person
- Feedback should be:
  - Respectful
  - Constructive
  - Actionable
- Ask for help early
- Knowledge sharing is part of the job

---

## 10. Continuous Improvement

This contract is a **living document**.

- Anyone can propose changes via Pull Request
- Processes should evolve as the team grows
- Simplicity is preferred unless complexity is justified

---

**By working in this repository, we agree to follow this contract.**
