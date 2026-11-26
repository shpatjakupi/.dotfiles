# Browser testing for GomuOS agents

This is the shared handbook for every agent that tests GomuOS in a real browser: the 5 domain
specialists, `gomuos-design-reviewer` and `gomuos-playwright-tester` (QA). Read it before your first
click.

## Where to run

All browser work runs on the VPS, as the `vegapunk` user, from the E2E checkout:

```bash
cd /home/vegapunk/e2e/next-app-template/e2e
```

- This is a clean copy of `origin/main`, owned by the `gomuos-prod-smoke` cron job.
- The job does `git reset --hard` on every run, so never commit here and never edit tracked files.
- Put your own scripts in `agent-runs/`. That folder is git-ignored and is left alone by the reset.
- If `node_modules` is missing, run `npm ci && npx playwright install chromium` once.

Write a spec in `agent-runs/<your-agent>-<date>.spec.ts` and run it with the `explore` project:

```bash
EXPLORE_URL=https://ordrupspizza.dk     npx playwright test --project=explore agent-runs/<file>   # prod (read-only)
EXPLORE_URL=https://testapp.gomuos.com  npx playwright test --project=explore agent-runs/<file>   # staging
```

```ts
import { test, expect } from "../fixtures";            // write guard on prod — always import from here
import { forceShopOpen } from "../helpers/shop";
import { openMenu, addItem, openCheckout, fillCustomer, chooseAsap,
         switchToDelivery, enterDeliveryAddress, acceptTerms, parseKr, PAID_TOPPING } from "../helpers/customer";

test("checkout: navn med bindestreg accepteres", async ({ page }) => {
  await forceShopOpen(page);          // only this browser sees the shop as open
  await openMenu(page);
  await addItem(page, "Margherita");
  await openCheckout(page);
  await page.getByLabel("Fulde navn").fill("Hans-Peter Sørensen");
  await page.screenshot({ path: "agent-runs/shots/checkout-navn.png", fullPage: true });
  await expect(page.getByLabel("Fulde navn")).toHaveValue("Hans-Peter Sørensen");
});
```

- The default device is Pixel 7 with locale da-DK, because most customers order from a phone.
- For desktop, add `test.use({ viewport: { width: 1440, height: 900 }, isMobile: false, hasTouch: false })`.
- `screenshot: "on"` keeps a screenshot of every test in `results/artifacts/`. Take your own with
  `page.screenshot()` too.
- Read the existing tests in `tests/` first. They show which selectors work in the current UI.

## Production vs. staging

| | Production `ordrupspizza.dk` | Staging `testapp.gomuos.com` |
|--|--|--|
| Real customers | Yes | No (TEST_MODE: orders are marked paid, no money moves) |
| What you may do | Read: open pages, the menu, item modals, the cart, fill in the checkout form, search addresses (`can-deliver`) | Everything, including placing orders, admin and fake Wolt callbacks |
| Never | Click "Bestil nu", log in to admin, submit any form, send Wolt callbacks | Use real people's data |
| Guard | `fixtures.ts` aborts every non-GET to prod (except `can-deliver` and `recommendations`) and fails the test | None |

- Always import `test` from `../fixtures`, never directly from `@playwright/test`. Otherwise the guard is off.
- When the shop is closed, `forceShopOpen(page)` lets you test the order flow. It only rewrites shop-config
  inside your own browser.
- Staging is behind on deploys. A bug that only shows on staging may already be fixed in prod, and the other
  way round. Say which one you saw it on.
- Staging admin login is in `E2E_STAGING_ADMIN_USERNAME` / `E2E_STAGING_ADMIN_PASSWORD`. If they are not
  set, skip admin flows and say so in your report. Do not create tickets about missing credentials.
- Fake Wolt callbacks: `helpers/wolt.ts` (`sendWoltEvent`). They work on staging only and need
  `WOLT_CLIENT_SECRET` for testapp.
- Known open blocker (2026-11): staging `createOrder` returns 500 because Bambora's test merchant does not have
  `testapp.gomuos.com` as an allowed domain. Shpat knows. Don't ticket it again. Test up to the payment step.

## From finding to ticket

1. **Reproduce it twice.** A single timeout is not a bug.
2. **Is it real?** Ask whether a customer or an employee would actually notice it, be blocked by it, pay the
   wrong price for it, or lose trust over it. If not, it is not a ticket.
3. **Already known?** Fetch `GET https://lab.gomuos.com/api/tickets?workspace=gomuos` with no status filter.
   - If there is an open ticket about the same thing, add a comment instead:
     `POST /api/tickets/{id}/comments { "author": "<you>", "body": "..." }`.
   - If a matching ticket was **rejected**, Shpat has decided. Leave it alone.
4. **Screenshot.** Upload it first:
   ```bash
   curl -s -H "Authorization: Bearer $LAB_API_KEY" \
        -F file=@agent-runs/shots/<name>.png -F uploadedBy=<you> \
        https://lab.gomuos.com/api/attachments
   ```
   The response has a `markdown` field. Put it in the description.
5. **Create the ticket.** Title and description are in Danish:
   ```json
   POST https://lab.gomuos.com/api/tickets
   {
     "title": "Verbum først: hvad der er galt",
     "description": "**Hvor:** prod/staging, side, enhed\n**Trin:** 1. … 2. …\n**Forventet:** …\n**Faktisk:** …\n\n![screenshot](...)\n\n**Sandsynlig årsag:** fil:linje hvis kendt\n**Genskab:** EXPLORE_URL=… npx playwright test --project=explore …",
     "severity": "critical | error | warning",
     "jobName": "<you>",
     "assignedAgent": "gomuos-frontend-developer | gomuos-backend-developer",
     "workspace": "gomuos"
   }
   ```
   - **critical** means customers cannot order or pay, or a wrong amount is charged.
   - **error** means a flow is broken or gives wrong data for some users.
   - **warning** means it works, but people get stuck or confused.

The ticket rules in your cron prompt always win. They currently say at most 3 tickets per run, only real
effects for customers or staff, and that zero tickets is a fine result.

## Clean up

Delete your spec and screenshots in `agent-runs/` when you are done (`rm -rf agent-runs/<your files>`).
Uploaded images live in the Lab.
