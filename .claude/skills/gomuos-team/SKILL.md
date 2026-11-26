---
name: gomuos-team
description: Complete overview of the GomuOS agent team — structure, roles, how tickets originate, the full pipeline from audit to implementation to testing, Lab API, cron wiring, and how to add or modify agents. Read this first when working with or modifying the GomuOS agent system.
---

# GomuOS Agent Team

A team of specialized Claude Code agents that autonomously audit, implement, and validate changes to the GomuOS food ordering platform. All agent actions require human approval via lab tickets at `lab.gomuos.com` before execution.

## Team Structure

```
gomuos-team/
├── BROWSER_TESTING.md  ← shared handbook: where/how to run Playwright, prod write guard, tickets
├── hunters/       ← run on cron: browser testers + designer, create tickets for what really fails
│   ├── gomuos-design-reviewer
│   ├── gomuos-admin-specialist
│   ├── gomuos-checkout-specialist
│   ├── gomuos-menu-specialist
│   ├── gomuos-orders-specialist
│   └── gomuos-wolt-specialist
├── devs/          ← implementers, triggered by approved tickets
│   ├── gomuos-frontend-developer
│   └── gomuos-backend-developer
├── validators/    ← validate after implementation
│   ├── gomuos-code-reviewer
│   └── gomuos-playwright-tester
├── manager/       ← orchestration, routes tickets, reads GOALS.md
│   └── gomuos-manager
└── infra/         ← GomuOS deployment knowledge
    └── gomuos-infra
```

## What Each Group Does

### Hunters (run on cron)
Since 2026-11 the hunters work like a real QA/design team. They **use the site in a real browser**
(Playwright, see `BROWSER_TESTING.md`) and don't hunt for problems by reading code. Each specialist works
through a test charter for its domain: read-only on prod, full flows on staging. It creates a ticket only
for something it saw fail, and attaches a screenshot. The designer proposes 1-3 improvements a day, each
with a before-screenshot and a rendered mockup. The cron prompt (`runHunterAudit`) points each one at its
skill file, because on the VPS the skills are only nested under `gomuos-team/`.

| Hunter | Domain | What it does on cron |
|--------|--------|-------------------|
| `gomuos-design-reviewer` | Look and UX of the customer site | Screenshots prod (mobile + desktop), 1-3 proposals with mockup |
| `gomuos-admin-specialist` | Admin panel | Prod: admin locked without login · Staging: shop config, hours, employees |
| `gomuos-checkout-specialist` | Checkout, Bambora, promo codes | Prod: cart maths, form, delivery, totals · Staging: order to Bambora |
| `gomuos-menu-specialist` | Menu and catalog | Prod: every item, image, price, options, recommendations vs. API |
| `gomuos-orders-specialist` | Order lifecycle, WebSocket | Staging: order → admin live → accept/complete/reject → customer status |
| `gomuos-wolt-specialist` | Wolt delivery | Prod: delivery quotes · Staging: fake Wolt callbacks through the whole flow |

The specialists also keep their old role (Mode 2): when the manager routes a domain ticket to them,
they split it into [BE]/[FE] sub-tickets.

### E2E suite (Vegapunk cron, no agent while it's green)
`next-app-template/e2e/`: the projects `prod-smoke` (read-only, write guard), `staging` and `explore`
(the agents' own scripts). `gomuos-prod-smoke` runs at 09:30 and 15:30 UTC. When something fails it starts
QA (`gomuos-playwright-tester`), which files at most one ticket per failing test.

### Devs (triggered by approved tickets)
Implement changes. Do NOT write code until a ticket is approved by the human.

- `gomuos-frontend-developer` — Next.js 14, TypeScript, Mantine UI 7
- `gomuos-backend-developer` — Spring Boot 3.1, Java 17, Hibernate, MySQL

### Validators (triggered after implementation)
Run after a developer deploys to staging.

- `gomuos-code-reviewer` — security, API contracts, conventions
- `gomuos-playwright-tester` (QA): clicks the changed feature through on staging and runs the staging suite,
  adding a regression test (as a PR) when coverage is missing. It also triages prod-smoke failures.

### Manager
Routes unassigned tickets to the right agent. **Never creates new tickets** (only splits an existing FE+BE ticket in two).

## How Tickets Originate

Tickets come from two sources:

**1. Hunters and the E2E suite (primary source)**
A hunter clicks through its domain in the browser, sees something fail, and creates a ticket with a screenshot:
```
gomuos-checkout-specialist clicks checkout on prod (write guard)
  → sees: the name "Hans-Peter" is rejected
  → uploads screenshot → POST /api/tickets { assignedAgent: "gomuos-frontend-developer" }
  → human approves → dev implements
```
When prod-smoke fails, QA does the same for each failing test.

**2. Validators (follow-up tickets)**
After a dev implements and deploys to staging, they create tickets for validators:
```
gomuos-frontend-developer deploys fix
  → POST /api/tickets { assignedAgent: "gomuos-playwright-tester" }
  → POST /api/tickets { assignedAgent: "gomuos-code-reviewer" }
```
If a validator finds a problem, it creates a new ticket back to the dev.

The manager does **not** create tickets — it only routes (changed 2026-10).

## Full Pipeline

```
[Cron] Hunter reads domain code
         ↓ finds issue
      Creates ticket (assignedAgent: gomuos-*-developer)
         ↓
      Human approves in lab.gomuos.com
         ↓
      Dev implements → deploys to testapp.gomuos.com
      Dev creates follow-up tickets:
        → gomuos-playwright-tester
        → gomuos-code-reviewer
         ↓
      Human approves both
         ↓
      Playwright runs E2E tests → pass/fail ticket
      Code reviewer reviews → issues ticket or clear
         ↓
      Done (or loop back to dev if issues found)
```

## Ticket Routing (Manager logic)

```
New unrouted ticket arrives
  ↓
gomuos-manager reads ticket
  ↓
Domain-specific? → route to specialist hunter
  ├── checkout/payment/promo     → gomuos-checkout-specialist
  ├── wolt/delivery/webhook      → gomuos-wolt-specialist
  ├── menu/food/beverage/filling → gomuos-menu-specialist
  ├── order lifecycle/ws         → gomuos-orders-specialist
  └── admin/shop config          → gomuos-admin-specialist
  ↓
Implementation ticket?
  ├── frontend                   → gomuos-frontend-developer
  └── backend                    → gomuos-backend-developer
  ↓
Post-implementation?
  ├── code review                → gomuos-code-reviewer
  └── E2E test                   → gomuos-playwright-tester
```

## Lab API

- **URL**: `https://lab.gomuos.com/api`
- **Auth**: `Authorization: Bearer $LAB_API_KEY`

| Endpoint | Use |
|----------|-----|
| `GET /api/tickets?status=pending` | Fetch open tickets |
| `POST /api/tickets` | Create ticket |
| `PATCH /api/tickets/{id}` | Assign agent, mark done |
| `GET /api/tickets/{id}/poll` | Poll for human approval |
| `POST /api/jobs` | Register cron job |
| `PATCH /api/jobs/{name}` | Update job status |

**Ticket format:**
```json
{
  "title": "Verb-first short description",
  "description": "What was found, why it matters, what to do",
  "severity": "info | warning | error | critical",
  "jobName": "gomuos-<agent-name>",
  "assignedAgent": "gomuos-<target-agent>"
}
```

## Cron Integration (Vegapunk)

Agents run as cron jobs in `vegapunk/src/infra/cron.ts`. Pattern:
```typescript
async function runAgent() {
  await lab.updateJobStatus("gomuos-agent-name", "running");
  try {
    // spawn Claude Code with the agent skill
    await lab.updateJobStatus("gomuos-agent-name", "success", output);
  } catch (err) {
    await lab.updateJobStatus("gomuos-agent-name", "error", err.message);
  }
}
```

Current cron jobs (UTC): `health-monitor` (every 15 min), `ticket-dispatcher` (every 3 min),
`gomuos-manager` (every 2h), and the hunters daily — admin 01:00, wolt 03:00, design-reviewer 06:00,
checkout 21:00, orders 23:00 — plus menu weekly (Mon 19:00). Hunter runs time out after 25 min. Hunters also do one startup run
after each vegapunk restart.

`gomuos-prod-smoke` runs at 09:30 and 15:30 UTC (`30 9,15 * * *`, no startup run), even while the
`gomuos` workspace is paused (`UNGATED_BY_WORKSPACE` in `cron.ts`; vacation, sleep and cost cap still apply). It runs the read-only
Playwright suite in `next-app-template/e2e` from its own checkout at `/home/vegapunk/e2e/next-app-template`.
A green run uses no Claude. Failing tests start the QA role (`gomuos-playwright-tester`), which files at most
one ticket per failing test, with a screenshot (or comments on an open ticket). The QA cost is billed to the
`gomuos-prod-smoke` job. Default model is `claude-opus-5-5` (`DEFAULT_MODEL` in `cron.ts`),
overridable per agent in the Lab.

### Hunter ticket rules (enforced in the cron prompt, `runHunterAudit`)
These override the individual hunter skills and GOALS.md. The design reviewer has its own variant: design problems
that cost orders or trust, each with a before-screenshot and a mockup, and never re-proposing something rejected.
- Max `HUNTER_MAX_TICKETS` (3) tickets per run.
- Only issues that are critical/serious, or have a real effect for customers on the ordering site
  or for staff in the admin panel. No cosmetic tweaks, refactors or speculative polish.
- Dedupe against ALL tickets in the workspace (incl. rejected and done), not just pending.
- Zero tickets is a normal result.

Why: before 2026-10 the prompt said "create tickets for any issues found" with no cap — the team
produced ~500 tickets against working production code.

## Project Goals

Each project repo can have a `GOALS.md` in its root. The manager reads this to understand current priorities:
```markdown
# Current Goals
- [ ] <active goal>
- [x] <completed goal>
## Priority: <what matters most right now>
```

## Platform

| | |
|--|--|
| VPS | `46.224.215.213` — `ssh root@46.224.215.213` |
| Production | `ordrupspizza.dk` |
| Staging | `testapp.gomuos.com` |
| Lab | `lab.gomuos.com` |
| Vegapunk | systemd on VPS — `/home/vegapunk/vegapunk/` |

## Skills Location

```
dotfiles: .dotfiles/.claude/skills/gomuos-team/
local:    ~/.claude/skills/  (installed flat by sync-skills)
```

## How to Add a New Agent

1. Create `dotfiles/.claude/skills/gomuos-team/<group>/<agent-name>/SKILL.md`
2. Update `manager/gomuos-manager/references/agents.md` with routing rules
3. Add cron job in `vegapunk/src/infra/cron.ts` if it runs on a schedule
4. Commit, push → run sync-skills on VPS

## How to Modify an Existing Agent

1. Edit the skill file in `dotfiles/.claude/skills/gomuos-team/<group>/<agent-name>/SKILL.md`
2. If routing changed → update `manager/gomuos-manager/references/agents.md`
3. Commit, push → sync-skills on VPS
