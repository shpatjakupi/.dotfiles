# Agent Roster

Full list of available agents, their responsibilities, and routing rules.

## Agents

### gomuos-design-reviewer
**Trigger**: Cron only (daily). It finds its own work; do not route tickets to it.
**Does**: Screenshots prod on mobile and desktop, and files 1-3 design proposals with a before-screenshot and a mockup, assigned to gomuos-frontend-developer.

### gomuos-code-reviewer
**Trigger**: Any new feature branch, PR, or significant refactor.
**Does**: Reviews code for correctness, security, performance, and adherence to project conventions (Spring Boot patterns, Next.js App Router conventions).
**Route when**: Ticket describes a code review request, or a feature ticket has been marked done and needs review before approval.

### gomuos-frontend-developer
**Trigger**: Feature requests, bug fixes, or UI changes on the Next.js frontend.
**Does**: Implements new pages, components, API routes, TypeScript interfaces, and service functions in `next-app-template`.
**Route when**: Ticket involves frontend code changes, new customer-facing features, or frontend bug fixes.

### gomuos-backend-developer
**Trigger**: Feature requests, bug fixes, or API changes on the Spring Boot backend.
**Does**: Implements entities, DTOs, DAOs, services, and controllers in `order-backend`. Handles DB schema changes, email templates, WebSocket events.
**Route when**: Ticket involves backend API, database, authentication, payment, Wolt integration, or server-side logic.

### gomuos-playwright-tester
**Trigger**: After a feature is implemented and deployed to staging (`testapp.gomuos.com`).
**Does**: QA. Clicks the changed feature through on staging in a real browser, runs the staging suite, and adds a regression test (PR) if coverage is missing. It also triages failures from the scheduled prod-smoke run.
**Route when**: A feature ticket has been implemented and needs E2E validation before production.

## Routing Decision Tree

```
Is it a visual/UX issue that needs implementing?
  → gomuos-frontend-developer

Is it a code quality concern or needs review?
  → gomuos-code-reviewer

Is it a new feature or bug fix?
  → Frontend change?  → gomuos-frontend-developer
  → Backend change?   → gomuos-backend-developer
  → Both?             → Split into one [FE] + one [BE] ticket, mark the original done

Has a feature been deployed to staging and needs E2E testing?
  → gomuos-playwright-tester
```

## Unroutable Tickets

If a ticket doesn't clearly map to one agent:
- If it is an FE+BE ticket, split it into one [FE] and one [BE] ticket and mark the original done
- Otherwise leave it unrouted and post a comment on it explaining the ambiguity. Shpat routes it by hand. Never create a new ticket for this.

## Agent Communication Pattern

Agents do not call each other directly. They communicate via tickets:
1. Agent A creates a ticket for Agent B (sets `assignedAgent: "gomuos-agent-b"`)
2. Human approves the ticket
3. Agent B picks it up on next run

The manager's job is to ensure tickets are routed before agents run — not to coordinate them in real-time.
