---
name: gomuos-lab
description: GomuOS Lab — Shpat's dashboard at lab.gomuos.com (he calls it "vegalab"). Three workspaces (gomuos for the food platform, kidsapp shown as "Bumble", vegalab for changes to the Lab and Vegapunk), 2FA login, image attachments, a built-in Claude chat (/chat) with ⚡ Udfør execution plans, the agent-fleet page (/fleet), the mobile layout, PWA and Web Push, Prisma schema, API routes, ticket status flow, UI components, deployment, migrations and gotchas. Use when building or debugging the Lab itself (not when working with agent skills or the order app).
---

# GomuOS Lab

Shpat's control center for the agent fleet. Agents create tickets; Shpat reviews, comments
(with images), approves or rejects, and spars with Claude in `/chat`. Lives at `lab.gomuos.com`.

## Tech Stack

| | |
|--|--|
| Framework | Next.js 14 (App Router), TypeScript |
| Database | MySQL via Prisma ORM |
| Styling | Tailwind CSS with custom `lab-*` theme tokens |
| Auth | Password + TOTP (2FA) → HMAC-signed session cookie; agents use `LAB_API_KEY` |
| Chat | Claude Code CLI (`claude -p`) inside the Lab pod |
| Hosting | K8s, namespace `gomuos`, server `46.224.215.213` |

**Local path:** `C:\Users\shpat\Desktop\projects\gomuos-lab`
**GitHub:** `shpatjakupi/gomuos-lab`
**K8s manifest:** `infra-gitops/apps/lab/`

## Workspaces

Every Ticket and Job belongs to exactly one workspace. Straw Hats and Revolutionaries were
retired and deleted on 2026-11-10 (DB rows, pages, APIs and the Project model are gone).

| Slug | Shown as | Purpose | UI |
|------|----------|---------|-----|
| `gomuos` | GomuOS | Maintains the food-ordering platform | `/tickets`, `/hunters`, `/jobs` |
| `kidsapp` | Bumble | Bumble App (children's app with the bumblebee). Approved tickets run `bumble-developer` (Vegapunk assigns it when no agent is set); skills are edited on `/fleet` | `/kidsapp` |
| `vegalab` | Vegalab | Changes to the Lab and Vegapunk, ordered from `/chat` (⚡ Udfør) and executed by Vegapunk | `/vegalab` |

The slug `kidsapp` stays so URLs, tickets and the `kidsapp-*` agent prefix keep working.

## Auth

- **Pages**: `middleware.ts` redirects to `/login` unless the `lab_session` cookie verifies.
- **`/api/*`**: middleware requires the session cookie OR `Authorization: Bearer $LAB_API_KEY`
  on every route except `/api/auth/login` and `/api/auth/logout`. Public without login (the PWA
  needs them before sign-in): `/manifest.webmanifest`, `/sw.js` and `/icons/*`. (Before 2026-11-10 `/api/*`
  was open and ticket PATCH, comments and skill commits had no check.) Routes may add stricter
  checks — the chat routes accept the session only.
- **Login**: `LAB_PASSWORD` + 6-digit TOTP code (`TOTP_SECRET`, RFC 6238, SHA-1/30 s,
  `src/lib/totp.ts`). 5 failures within 15 min lock login. Without `TOTP_SECRET` the code
  isn't required.
- **Session**: `"<expires>.<hmac(expires)>"` signed with `SESSION_SECRET` (`src/lib/session.ts`,
  Web Crypto so it runs in edge middleware). 30-day lifetime. Rotating `SESSION_SECRET` logs
  everyone out.
- **QR for the authenticator app**: Shpat runs `ssh root@46.224.215.213 /root/lab-2fa-qr.sh`
  in his own terminal. Never run it inside a Claude session — the secret would land in the transcript.

## Prisma Schema (abridged)

```prisma
model Workspace  { id, slug @unique, name, description?, pausedUntil?, tickets, jobs }      // lab_workspaces
model Job        { id, workspaceId, name @unique, description, schedule, enabled,
                   model?, reasoningEffort?, notifyOnFailure, dailyCostCapUsd?, pausedUntil?,
                   runNowRequestedAt?, lastRunAt?, lastStatus?, lastOutput?, tickets, runs } // lab_jobs
model JobRun     { id, jobId (cascade), status, output?, costUsd?, model?, startedAt, finishedAt? } // lab_job_runs
model Setting    { key @id, value }   // concurrency_limit | vacation_mode_until | vegapunk_restart_requested_at
model Ticket     { id, workspaceId, jobId?, title, body, severity, status, assignedAgent?,
                   delegatedBy?, createdAt, updatedAt, resolvedAt?, executions, comments, attachments } // lab_tickets
model Comment    { id, ticketId?, author, body, createdAt }                                  // lab_comments
model Execution  { id, ticketId, status, log?, startedAt, finishedAt? }                      // lab_executions
model Attachment { id, ticketId? (cascade), filename, mimeType, sizeBytes, data LongBlob, uploadedBy, createdAt } // lab_attachments
model ChatThread { id, title, agent? (dropdown, NULL = automatic, migration 013), ticketId? (chat about a ticket, migration 015),
                   createdAt, updatedAt, messages }                                          // lab_chat_threads
model PushSubscription { id, endpoint @unique, p256dh, auth, types? (comma list, NULL = all), userAgent?,
                   createdAt, lastSentAt? }                                                  // lab_push_subscriptions (migration 012)
model ChatMessage{ id, threadId (cascade), role user|assistant, content, status pending|done|error, createdAt,
                   planTitle?, planBody?, planAgent?, planStatus? pending|approved|rejected, ticketId? } // lab_chat_messages
```

Full definitions: `prisma/schema.prisma`.

## Ticket Status Flow

```
pending ──→ approved ──→ in_progress ──→ done
   │                                      ↑
   │         ↓ (human clicks "Spørg agent")
   │      needs_response ──→ in_progress ──→ pending (agent answered)
   │
   └──→ rejected
```

| Status | Meaning |
|--------|---------|
| `pending` | Waiting for human review |
| `approved` | Human approved — dispatcher will spawn the agent |
| `in_progress` | Dispatcher has picked it up, agent is running |
| `needs_response` | Human posted a question via "Spørg agent" |
| `done` | Agent completed the task |
| `rejected` | Human rejected it |

`resolvedAt` is set when status becomes `done` or `rejected`.

## API Routes

Every route needs the session or the API key (see Auth).

| Method | Path | Notes |
|--------|------|-------|
| `GET` | `/api/tickets` | `?status=` and `?workspace=` filters |
| `POST` | `/api/tickets` | API key only. Body: `{ title, description, severity, jobName?, assignedAgent?, delegatedBy?, workspace? }`. `workspace` defaults to `"gomuos"`. |
| `GET` | `/api/tickets/:id` | Includes `job`, `executions`, `comments` |
| `PATCH` | `/api/tickets/:id` | Update `status`, `assignedAgent`. Also accepts `executionLog`+`executionStatus` to create an Execution row |
| `GET` | `/api/tickets/:id/poll` | Returns `{ id, status }` — used by Vegapunk to wait for approval |
| `GET` / `POST` | `/api/tickets/:id/comments` | Body: `{ author, body, askAgent? }`. `askAgent: true` → `needs_response` |
| `POST` | `/api/attachments` | Multipart: `file` (PNG/JPEG/WebP/GIF, ≤ 5 MB, type checked by magic bytes — no SVG), `ticketId?`, `uploadedBy?`. Returns `{ id, url, markdown }` — paste `markdown` into a ticket body or comment |
| `GET` | `/api/attachments/:id` | Serves the image (session or API key) |
| `GET` / `POST` | `/api/chat/threads` | Session only. POST `{ message }` starts a thread |
| `GET` / `PATCH` / `DELETE` | `/api/chat/threads/:id` | Thread with messages. PATCH `{ agent: name\|null }` sets the thread's agent. POST `/api/chat/threads` also takes `agent` |
| `POST` | `/api/chat/threads/:id/messages` | `{ message }` — 409 while a reply is pending |
| `POST` | `/api/chat/threads/:id/plan` | ⚡ Udfør — Claude writes an execution plan (session only) |
| `POST` / `PATCH` | `/api/chat/plans/:id` | `{ action: approve\|approve_ask\|reject }` — a plan becomes an approved ticket; a comment proposal is posted on the thread's ticket. PATCH `{ planBody }` edits a pending comment proposal |
| `POST` | `/api/tickets/:id/chat-thread` | Session only. The ticket's chat thread (created on first use) |
| `GET` / `POST` / `PATCH` / `DELETE` | `/api/push` | Session only. This device's push subscription and its types (`?endpoint=` on GET) |
| `POST` | `/api/push/test` | Session only. `{ endpoint }` sends a test notification to that device |
| `GET` / `POST` | `/api/jobs` | List (`?workspace=`) / upsert. Terminal `lastStatus` appends a `JobRun` |
| `PATCH` | `/api/jobs/:name` | Controls: `schedule`, `enabled`, `model`, `reasoningEffort`, `notifyOnFailure`, `dailyCostCapUsd`, `pausedUntil`, `runNowRequestedAt` (null only) |
| `POST` | `/api/jobs/:name/run-now` | Vegapunk's poller fires + clears within 30 s |
| `GET` | `/api/jobs/:name/runs?limit=10` | Last N JobRun rows |
| `GET` | `/api/jobs/cost-summary` | `[{name, dailyUsd}]` — source of truth for the daily cost cap |
| `GET` / `PATCH` | `/api/workspaces/:slug` | `{ pausedUntil: ISO\|"forever"\|null }` pauses the whole team |
| `GET` / `PATCH` | `/api/settings` | Global k/v settings |
| `PUT` | `/api/skills/file` | Commits a skill `.md` to `.dotfiles` via `GITHUB_TOKEN` |
| `POST` | `/api/skills/feedback`, `/api/agents/feedback` | Create skill/agent feedback tickets |

Agents attaching images: `curl -H "Authorization: Bearer $LAB_API_KEY" -F file=@x.png -F ticketId=42 -F uploadedBy=<agent> https://lab.gomuos.com/api/attachments`, then put the returned `markdown` in a comment.

## Comments and images

- Ticket comments (`CommentThread.tsx`): "Spørg agent" flips the ticket to `needs_response`; the
  dispatcher runs the agent in respond-only mode and it flips back to `pending`.
- Images: 📎 button or Ctrl+V in the comment box uploads and inserts `![alt](/api/attachments/N)`.
  `MarkdownBody` renders images inline (click → full size).
- `author === "human"` → human bubble; anything else is an agent.

## Chat (`/chat`)

Lab's own Claude engine — independent of Vegapunk. `src/lib/chat.ts`:
- Each turn runs `claude -p --tools Read,Grep,Glob` in `/data/chat` inside the pod. It can read
  and propose, never change anything itself.
- Context, refreshed at most every 5 min: `./dotfiles` (tarball of the `.dotfiles` repo),
  `./code/gomuos-lab` and `./code/vegapunk` (tarballs via `GITHUB_TOKEN`, best effort) and
  `./lab` (workspaces.md, jobs.md, tickets/<slug>.md with comments). Images referenced in the
  thread are written to `./images` so Claude can Read them.
- The last 30 messages go into the prompt (no `--resume`). The reply runs in the background; the
  UI polls every 2.5 s. A reply pending > 10 min is marked as lost (pod restart).
- Model from `CLAUDE_MODEL` (Opus 5.5); auth from `CLAUDE_CODE_OAUTH_TOKEN` (shared with Vegapunk
  and pizzacrew-inbox, expires 2027-08-18).

### Agent dropdown

`/chat` has an **Agent** dropdown per thread. The list is `CHAT_AGENTS` in `src/lib/agents.ts` (name,
workspace, skill path, code repo); names must match Vegapunk's dispatcher (`AGENT_SKILLS` and
`getCwdForTicket` in vegapunk `src/infra/cron.ts`). With an agent chosen, the chat's system prompt tells
Claude to read that agent's skill and team overview, and the agent's repo is downloaded to
`./code/<repo>` as well. "Automatisk" (NULL) is the old behaviour. The chat warns when the agent's
workspace is paused, because its tickets then wait.

### ⚡ Udfør (execution plans → the agent's workspace)

- `POST /api/chat/threads/:id/plan` adds the user message "⚡ Udfør — …" and a pending assistant
  turn that runs `runClaudeJson` with `{reply, agent, title, plan}`. `agent` is the thread's agent or
  `none`; on "Automatisk" it is `lab-developer|vegapunk-developer|none`.
  The plan is stored on the message (`planTitle`, `planBody`, `planAgent`, `planStatus`, migration 011).
- `POST /api/chat/plans/:id {action: approve|reject}` (session only). **Approve is the one approval**:
  it creates a ticket in the agent's workspace (`vegalab`, `kidsapp` for bumble-developer, `gomuos`
  for gomuos-*) with `status: "approved"`, `assignedAgent` = the agent and
  `delegatedBy: "lab-chat"`, stores `ticketId` and supersedes older pending plans in the thread.
- Vegapunk's dispatcher then runs the agent and deploys. The flow and the agents are described in
  the `vegalab-team` skill.

### Chat about a ticket (on the ticket page)

The bottom of `/tickets/:id` has two tabs, **💬 Kommentarer** and **🤖 Spar med Claude** (`TicketDiscussion.tsx`).
The chat tab is `ChatPanel` with `embedded` (no thread list or agent picker) on the ticket's own thread:
`POST /api/tickets/:id/chat-thread` finds or creates it (`ChatThread.ticketId`, agent = the ticket's agent).
- `ticketContext()` in `lib/chat.ts` puts the whole ticket at the top of the prompt: body, every comment and
  every execution with the tail of its log.
- ⚡ Udfør there writes a **comment proposal**, not a plan: `planAgent = "comment"` (`COMMENT_PLAN`). Shpat
  can edit it (`PATCH /api/chat/plans/:id { planBody }`) and then `approve` (post as `human`) or
  `approve_ask` (post + `needs_response`, like "Spørg agent"). No ticket is created.
- ChatPanel fires the window event `lab:ticket-changed`; `CommentThread` then fetches the new comment.
- Ticket threads are left out of the `/chat` list and `GET /api/chat/threads`.
- Approved plans in `/chat` show the live status of their ticket (polled every 10 s).

## Skill editor (✨ Forbedr med AI)

Every `SkillCard` (on `/fleet` and the team agent pages) has a chat per skill file — modelled on
pizzacrew-inbox's Playbook studio. `src/lib/skill-chat.ts`:
- Claude gets the current file (fresh from GitHub via `readSkillFile`), the last 20 messages for that
  path, and Read/Grep/Glob over the dotfiles export; it answers with JSON `{reply, summary, edits[]}`.
- Edits are search/replace (`applyEdits` in `src/lib/diff.ts`, one retry if a search text misses). The
  full new content is stored as the proposal with the blob sha it was made against.
- **Anvend** re-reads the file; if the sha moved on it refuses, otherwise `commitSkillFile` commits to
  dotfiles and other pending proposals for that file are rejected. Table `lab_skill_chat_messages`
  (migration 010). Routes: `GET/POST /api/skills/chat?path=`, `POST /api/skills/chat/:id {action}` — session only.

## Mobile, PWA and push

The Lab is built mobile-first for Shpat's iPhone (tested at 375 px on iPhone 14 / Pixel 7):
- `.lab-page` / `.lab-main` (globals.css) are the page shell: bottom padding for the bottom bar plus
  safe-area insets. Below 768 px inputs are forced to 16 px (no iOS zoom) and buttons get 44 px.
- `Sidebar.tsx` is the desktop sidebar (`md:flex`) **and** the phone top bar (☰, 🔔), drawer and bottom
  bar (GomuOS, Bumble, Vegalab, Chat, Mere). New nav items go in `nav`; keep the external "▶️ Spil".
- Lists are cards on phones and tables on desktop: `TicketList.tsx` (shared by /tickets, /kidsapp,
  /vegalab), `JobRow` `variant="card"`. `/chat` shows either the thread list or one thread on phones.
- Modals use `Sheet.tsx` (bottom sheet on phones), portalled to `document.body` — a `backdrop-blur`
  parent would otherwise trap `position: fixed`.

**PWA**: `src/app/manifest.ts` ("Vegalab", start `/tickets`, standalone), icons in `public/icons/`
(made by `scripts/make-icons.mjs`), `public/sw.js` (shows pushes, opens `data.url` on click; no caching).
`InstallPrompt.tsx` shows the "Føj til hjemmeskærm" banner in iOS Safari and a welcome card with push
settings the first time the installed app opens. iOS only allows push in the installed app.

**Web Push** (`src/lib/webpush.ts`): VAPID + aes128gcm by hand on `node:crypto` — no `web-push`
package (tested against the RFC 8291 vector in `webpush.test.ts`, run with `npx tsx`). Keys
`VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` are in `gomuos-lab-auth`; without them push is silently off.
`src/lib/push.ts` fires from the routes Vegapunk already calls, so Vegapunk needs no change:

| Type | Fired by |
|------|----------|
| `agent_comment` | `POST /api/tickets/:id/comments` with author ≠ `human` |
| `ticket_pending` | `POST /api/tickets` with status `pending` |
| `vegalab` | Vegalab ticket → `done`, or `in_progress → pending` with no agent comment since (= failed) |
| `job_failed` | `POST /api/jobs` with `lastStatus: error`; the same ticket transitions outside Vegalab |
| `job_done` | `POST /api/jobs` success, except `ROUTINE_JOBS` (health-monitor, ticket-dispatcher, gomuos-manager); other tickets → `done` |

Events are queued 4 s; a device that would get 4+ at once gets one summary. `notify()` never throws —
a push failure must not break the API call. Subscriptions answered 404/410 are deleted. A push opens
the ticket or `/jobs?job=<name>` (focus panel with the last runs). Users pick types under 🔔 or /settings.

## UI Structure

```
src/
├── app/
│   ├── login/                 password + TOTP code
│   ├── tickets/, hunters/, jobs/        (gomuos)
│   ├── kidsapp/                         (Bumble tickets)
│   ├── fleet/                 Agent-flåden — mirrors projects/agent-fleet.code-workspace (ENTRIES)
│   ├── chat/                  Chat med Claude
│   ├── settings/              vacation mode, concurrency, restart-vegapunk
│   └── api/                   (see routes above)
├── components/
│   ├── Sidebar.tsx            groups: GomuOS / Bumble / Vegalab / Globalt + phone top/bottom bar
│   ├── TicketList.tsx         ticket cards for a workspace: Åbne (default, status filters) / ✅ Udført / Afvist
│   ├── Sheet.tsx, PushBell.tsx, PushPanel.tsx, InstallPrompt.tsx   (PWA + push UI)
│   ├── ChatPanel.tsx          thread list + messages + image upload + polling
│   ├── CommentThread.tsx, MarkdownBody.tsx
│   ├── TeamSkills.tsx         skill cards for a team, or any folder via `folder` (used by /fleet)
│   ├── TeamAgents.tsx, TeamJobs.tsx, JobRow.tsx, AgentControls.tsx, TeamPauseControl.tsx
│   ├── StatusBadge.tsx, TicketActions.tsx, ScheduleEditor.tsx, SettingsForm.tsx, Tooltip.tsx
│   └── SkillCard.tsx, SkillFeedbackForm.tsx, AgentCard.tsx, AgentFeedbackForm.tsx
└── lib/
    ├── session.ts             HMAC session, API key check, password check (edge-safe)
    ├── auth.ts                isAuthenticated() via next/headers + re-exports
    ├── push.ts, webpush.ts, push-client.ts   (push triggers, Web Push sender, browser side)
    ├── totp.ts, chat.ts, claude.ts, attachments.ts, skills.ts, workspace.ts, prisma.ts
```

When the fleet VS Code workspace gains or loses a folder, update `ENTRIES` in `src/app/fleet/page.tsx` too.

## Agent Controls

Every `/<team>/agents` page renders `TeamJobs` → `JobRow` rows; a row expands into
`AgentControls` (sleep/wake, run-now, model, effort, daily cost cap, notify, last 5 runs).
`TeamPauseControl` toggles `Workspace.pausedUntil`. Global vacation mode and concurrency live on
`/settings`. Semantics of the hot-reload live in vegapunk (see `vegapunk-assistant`).

## Workspace helper

Resolve workspace IDs via `getWorkspaceIdBySlug()` / `isWorkspaceSlug()` from `src/lib/workspace.ts`
(`WORKSPACE_SLUGS = ["gomuos", "kidsapp", "vegalab"]`). Adding a workspace: append the slug there, insert a
`lab_workspaces` row, add a Sidebar group and pages, and a `<team>-team/` skill folder.

## Tailwind Theme Tokens

`lab-bg` (page), `lab-surface` (cards), `lab-border`, `lab-muted`, `lab-text`, `lab-dim`,
`lab-accent` / `lab-accent-hover` — defined in `tailwind.config.ts`.

## Deployment

- **Image**: `node:22-bookworm-slim` with `@anthropic-ai/claude-code` installed globally.
  Node 22 is required — on Node 20 npm silently installs Claude Code 2.1.197, which can't run
  current models. `HOME=/data/home`, `DATA_DIR=/data`.
- **CI**: every push to `main` → `ghcr.io/shpatjakupi/gomuos-lab:latest`.
- **Pod**: `imagePullPolicy: Always`, limits 1536Mi / 1 CPU (the chat runs Claude in the pod).
- **Secrets**: `gomuos-lab-secret` (DATABASE_URL, LAB_PASSWORD, LAB_API_KEY, GITHUB_TOKEN — in
  infra-gitops) and `gomuos-lab-auth` (SESSION_SECRET, TOTP_SECRET, CLAUDE_CODE_OAUTH_TOKEN, VAPID_PUBLIC_KEY, VAPID_PRIVATE_KEY —
  **not in git**, created with kubectl). When the Vegapunk token is renewed, update `gomuos-lab-auth` too.
  Rotating the VAPID keys invalidates every phone's subscription — push must then be turned on again.

```bash
# After CI is green:
ssh root@46.224.215.213 "kubectl rollout restart deployment/gomuos-lab -n gomuos && kubectl rollout status deployment/gomuos-lab -n gomuos --timeout=240s"
```

## Schema Migrations

The Prisma CLI does not run in the container. Keep a SQL file in `prisma/migrations/NNN_name.sql`
and apply it by hand. The DB password contains URL-encoded characters, so parse DATABASE_URL properly:

```bash
scp prisma/migrations/0NN_name.sql root@46.224.215.213:/tmp/m.sql
ssh root@46.224.215.213 'URL=$(kubectl get secret gomuos-lab-secret -n gomuos -o jsonpath="{.data.DATABASE_URL}" | base64 -d)
eval $(python3 -c "import sys,shlex,urllib.parse as u;p=u.urlparse(sys.argv[1]);print(\"U=%s P=%s DB=%s\" % (p.username, shlex.quote(u.unquote(p.password)), p.path.lstrip(\"/\")))" "$URL")
kubectl exec -i mysql-0 -n gomuos -- env MYSQL_PWD="$P" mysql -u "$U" "$DB" < /tmp/m.sql'
```

Order:
- **Adding** tables/columns: apply SQL first, then deploy the code that uses them.
- **Dropping** columns/tables: deploy code that no longer uses them first, then apply SQL
  (the old client selects every column and breaks if one disappears).
- New NOT NULL column on an existing table: add as NULL → backfill → MODIFY NOT NULL → FK last.

Take a backup before destructive changes: `mysqldump --single-transaction --no-tablespaces` into
`/root/backups/` (see 2026-11-10 `gomuos_lab-before-fleet-cleanup-*.sql.gz`).

## Known Gotchas

- **`dynamic = "force-dynamic"`** on every page that reads the DB.
- **`searchParams` / `params` are Promises** in this Next.js setup — always `await` them.
- **Stale `.next/types`** after deleting pages makes `tsc` fail — `rm -rf .next` and rebuild.
- **Workspace defaulting**: write endpoints default `workspace` to `"gomuos"`; Bumble agents must send `"workspace": "kidsapp"`.
- **Rollout window**: right after a rollout the old pod can answer 504 for a few seconds while terminating.
