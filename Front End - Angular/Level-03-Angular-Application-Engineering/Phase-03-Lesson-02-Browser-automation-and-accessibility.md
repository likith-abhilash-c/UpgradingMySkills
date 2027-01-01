# 03.03.02 · Browser automation and accessibility

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-01-Angular-tests-and-HTTP-doubles.md) · [Next Lesson](../Level-04-Node-js-APIs-and-PostgreSQL/Phase-01-Lesson-01-Node-modules-configuration-and-files.md)

**⬜ Not Started** · Intermediate · 5 h including practice · High interview priority

**Prerequisite** — [Angular tests and HTTP doubles](Phase-03-Lesson-01-Angular-tests-and-HTTP-doubles.md)

## The problem

CI intermittently clicks Save before validation completes.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Search and editing console**.

## How it works

A browser test drives the rendered application.

Role and accessible name approximate how users locate controls. Playwright locators resolve against current DOM and actions wait for actionability. Web-first assertions retry until a condition or timeout. Separate test data avoids order dependence. Accessible locators still leave manual keyboard and screen-reader work.

## Worked example

Use the standalone Angular workspace. Place the fragment in the matching component, service, route file or spec. Import the named dependencies shown.

```ts
import {test,expect} from '@playwright/test';
test('search survives reload',async ({page})=>{
 await page.goto('/tickets');
 await page.getByRole('searchbox').fill('printer');
 await page.getByRole('button',{name:'Search'}).click();
 await expect(page).toHaveURL(/q=printer/);
 await page.reload();
 await expect(page.getByRole('searchbox')).toHaveValue('printer');
});
```

### Predict, then check

Configure baseURL for the running app and a labeled input of type search. Waiting for the URL before reload avoids racing navigation. A failure after reload isolates restoration from submission.

## Troubleshooting drill

Fixed sleeps hide timing defects. Collect a trace on retry, inspect action logs and network timing, then reproduce with seeded data. Mask sensitive information in retained traces.

## Practical assignment · Search and editing console

Finish the console. Seed two search responses in reverse order. Exercise invalid save, retry, route refresh and keyboard traversal. Run the suite three times from clean state with no arbitrary sleeps.

## Interview rehearsal

**What belongs in end-to-end coverage?**

**30 seconds** — A few critical journeys crossing real boundaries. I test many input combinations lower down where failures are easier to isolate and execution is faster.

**Two-minute answer outline** — I wait for a user-visible condition such as the URL change. A fixed pause assumes that every environment finishes within the same interval and can fail unpredictably.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would seed independent data per test, use accessible locators and capture traces on failure. I would separate failures due to unavailable services from genuine regressions by checking the network and UI timeline together.

**Interviewer follow-up** — Why can an accessible role locator match multiple elements?

## Reading path

- **🔴 Mandatory reading** · [Best Practices](https://playwright.dev/docs/best-practices) · 15 min
  - Focus on isolation and locators. For interviews, be ready to avoid flaky tests.

- **🟡 Recommended reading** · [label HTML label element - HTML](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/label) · 12 min
  - Focus on explicit association. For interviews, be ready to test a control name.

- **🟢 Advanced and optional reading** · [Validate form input](https://angular.dev/guide/forms/form-validation) · 20 min
  - Focus on custom validators. For interviews, be ready to place errors correctly.

## Quick revision and self-check

> A browser test drives the rendered application. A few critical journeys crossing real boundaries. I test many input combinations lower down where failures are easier to isolate and execution is faster.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-01-Angular-tests-and-HTTP-doubles.md) · [Next Lesson](../Level-04-Node-js-APIs-and-PostgreSQL/Phase-01-Lesson-01-Node-modules-configuration-and-files.md)
