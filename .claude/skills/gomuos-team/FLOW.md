# GomuOS-teamet — sådan fungerer flowet

Opdateret 2026-11-26. Hunterne er browser-testere og designer: de klikker sig gennem sitet
i stedet for at læse kode. Prod-smoke kører to gange om dagen, og QA sorterer fejlene.
Hunterne laver maks 3 tickets, manageren sender kun tickets videre, og Opus 5.5 er standardmodel.

> **Status:** workspace `gomuos` er pauset (`pausedUntil = 9999-12-31`). Alle jobs bliver
> sprunget over, indtil pausen fjernes i Lab'en. Undtagelse: `gomuos-prod-smoke` kører trods pausen
> (`UNGATED_BY_WORKSPACE`), så prod altid bliver overvåget.

**Se som diagram:** åbn preview med `Ctrl+Shift+V` (eller `Ctrl+K V` for side om side).
Kræver udvidelsen *Markdown Preview Mermaid Support* (`bierner.markdown-mermaid`).

## Hovedflow

```mermaid
flowchart TD
    VP["🤖 <b>Vegapunk</b> · cron.ts<br/>Gates før hvert job: vacation → workspace-pause<br/>→ agent sover/disabled → cost-cap<br/>Maks 2 Claude-processer ad gangen"]

    VP -->|"dagligt (UTC)"| H
    VP -->|"dagligt 06 UTC"| DR
    VP -->|"09:30 + 15:30 UTC"| SM
    VP -->|"hver 2. time"| M
    VP -->|"hvert 3. minut"| D

    H["🔍 <b>1. Specialister = browser-testere</b><br/>01 admin · 03 wolt · 21 checkout<br/>23 orders · man 19 menu<br/>(+1 kørsel ved hver genstart)<br/><br/>• klikker deres testplan igennem<br/>prod skrivebeskyttet · staging fuldt<br/>• kun det, der fejler i browseren<br/>• maks 3 tickets · 0 = fint"]

    DR["🎨 <b>Design-reviewer</b><br/>screenshots af prod (mobil + desktop)<br/>1-3 forslag med før-billede + mockup"]

    SM["🧪 <b>Prod-smoke</b><br/>4 Playwright-tests, skrivespærre<br/>grønt = ingen Claude, ingen besked"]
    SM -->|"test fejler"| QA["🎭 <b>QA</b> (playwright-tester)<br/>læser fejl, screenshot, trace<br/>maks 1 ticket pr. fejlet test<br/>📱 Telegram 🔴"]

    M["🧭 <b>2. Manager</b><br/>Sender tickets uden modtager videre<br/>Opretter ALDRIG nye tickets<br/>(må kun dele en FE+BE-ticket i to)"]

    H -->|"POST ticket + screenshot"| P
    DR -->|"POST ticket + billeder"| P
    QA -->|"POST ticket + screenshot"| P
    M -->|"sætter modtager"| P
    M -.->|"bred ticket"| S

    S["🧩 <b>Specialist</b><br/>deler op i [BE]/[FE]-under-tickets"]
    S -.-> P

    P[("📋 <b>Lab</b> · pending")]
    P --> U{"👤 <b>3. Du</b><br/>godkender?"}
    U -->|"afvis"| R(["rejected · slut"])
    U -->|"godkend"| A[("approved")]

    D["⏱️ <b>4. Ticket-dispatcher</b><br/>starter den tildelte agent"]
    A --> D

    D --> DEV["💻 <b>5. Udvikler</b> (frontend / backend)<br/>kode → commit → push → staging<br/>testapp.gomuos.com<br/>Krav: intet uncommittet, alt pushet"]

    DEV -->|"opfølgende ticket"| CR["🔒 code-reviewer<br/>sikkerhed · API · konventioner"]
    DEV -->|"opfølgende ticket"| PW["🎭 QA (playwright-tester)<br/>klikker den ændrede funktion igennem<br/>på staging + kører staging-suiten"]

    CR -->|"pending → 👤 godkender"| V{"<b>6. Validering</b><br/>OK?"}
    PW -->|"pending → 👤 godkender"| V

    V -->|"fejl → ny ticket til udvikler"| P
    V -->|"OK"| DONE(["done"])

    DONE --> PROD["🍕 <b>7. Produktion</b> · ordrupspizza.dk<br/>👤 MANUELT: opdatér image-digest i infra-gitops<br/>Agenterne kan ikke deploye til prod"]

    D -.->|"agent fejler"| F["⚠️ Ticket sættes tilbage til <b>pending</b><br/>📱 Telegram-besked til dig"]
    F -.-> P

    classDef human fill:#fde68a,stroke:#b45309,color:#111
    classDef lab fill:#dbeafe,stroke:#1d4ed8,color:#111
    classDef warn fill:#fee2e2,stroke:#b91c1c,color:#111
    classDef prod fill:#dcfce7,stroke:#15803d,color:#111
    class U,PROD human
    class P,A lab
    class F warn
    class DONE prod
```

**Sidevej (stiplet):** Er en ticket bred eller domænetung (fx "checkout føles langsomt"),
kan manageren sende den til en specialist i stedet for en udvikler. Specialisten deler den op
i præcise `[BE]`/`[FE]`-under-tickets, som går tilbage til `pending` og skal godkendes af dig.

## Når noget fejler

Fejler en agent (rate-limit, timeout, uncommittet kode, ikke pushet), sætter dispatcheren
ticketen tilbage til **`pending`**, ikke til `approved`. Du får en Telegram-besked og
godkender igen i Lab'en, når årsagen er løst. Ved `approved` ville ticketen blive samlet op
igen efter 3 minutter og hamre løs på en rate-limited API.

## Ved siden af

| Job | Interval | Hvad |
|---|---|---|
| `health-monitor` | hvert 15. min | Tjekker pods i `gomuos`-namespacet |

## Model

Standard er `claude-opus-5-5` (`DEFAULT_MODEL` i `cron.ts`). Den kan ændres per agent i Lab'en:
Opus 5.5 · Sonnet 5 · Haiku 4.5 · Fable 5.1.

## Hvor det bor

| Del | Fil |
|---|---|
| Timing, prompts, gates, dispatcher | `vegapunk/src/infra/cron.ts` |
| Hunter-regler (maks 3 osv.) | `runHunterAudit` i `cron.ts` |
| Manager-regler | `runManager` i `cron.ts` + `manager/gomuos-manager/SKILL.md` |
| Agenternes skills | `.dotfiles/.claude/skills/gomuos-team/<gruppe>/<agent>/SKILL.md` |
| Prioriteter | `gomuos-team/GOALS.md` |
