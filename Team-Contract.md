# Team Engineering Contract

This document defines how we work together as a team.  
Its goal is to ensure **clarity, quality, and collaboration** while keeping processes simple and effective.

---

## 1. Core Principles

- We prioritize **code quality over speed**
- We communicate early and clearly
- We respect each other’s time and feedback
- We leave the codebase better than we found it
- If something is unclear, we document it

---

## 2. Team Culture

- Reviews are about the **code**, not the person
- Feedback must be:
  - Respectful
  - Constructive
  - Actionable
- Asking questions is encouraged
- Asking for help early is a strength, not a weakness
- Knowledge sharing is part of everyone’s responsibility
- We value consistency, transparency, and ownership

---

## 3. Team Meetings

### Weekly Sync Meeting

- **Day:** Tuesday  
- **Time:** 7:00 PM  
- **Purpose:**
  - Align on priorities
  - Review progress and blockers
  - Coordinate upcoming work
  - Raise technical or organizational concerns

Attendance is expected unless previously communicated.

---

## 4. Git Branching Strategy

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

## 5. Pull Request Workflow

Even in a small team, **Pull Requests are mandatory**.

### Pull Request Rules

- Every change must be submitted via a PR
- Minimum **1 reviewer** required
- The author is responsible for:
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

## 6. Issues and Work Organization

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

## 7. Project Board (Kanban)

We use a **GitHub Project Board** to visualize work.

### Columns

- **Backlog** → Approved but not started
- **In Progress** → Actively being worked on
- **In Review** → PR opened and under review
- **Done** → Merged and completed

### Rules

- Every issue must be in the board
- Tasks must move across columns as work progresses
- Avoid working on tasks not visible on the board

---

## 8. Task Ownership & Responsibility

- Each issue has **one clear owner**
- Ownership means:
  - Driving the task to completion
  - Communicating blockers
  - Keeping the issue and board status updated

Collaboration is encouraged, ownership is explicit.

---

## 9. Automation & Continuous Integration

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

## 10. Code Quality & Standards

- Follow existing project conventions
- Prefer clarity over cleverness
- Keep commits small and focused
- Use meaningful commit messages

If a rule is unclear or missing, propose improvements.

---

## 11. Continuous Improvement

This contract is a **living document**.

- Anyone can propose changes via Pull Request
- Processes should evolve as the team grows
- Simplicity is preferred unless complexity is justified

---

**By working in this repository, we agree to follow this contract.**
