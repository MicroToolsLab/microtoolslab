# Bug report examples for manual QA

These fictional examples illustrate reproducible defect reports. No customer data is used.

## Example 1: Cart quantity resets after refresh

- Environment: Demo web shop, desktop browser, test account.
- Preconditions: Cart contains one item.
- Steps: Open cart; change quantity to 2; refresh the page.
- Expected: Quantity remains 2.
- Actual: Quantity returns to 1.
- Frequency: 3/3 attempts in this fictional scenario.
- Impact: Customers may order fewer items than intended.
- Evidence: Attach before/after screenshots with account details removed.

## Example 2: Required field error is not announced

- Environment: Demo registration form, keyboard and screen reader.
- Steps: Leave email empty; submit; listen for feedback.
- Expected: Error is announced and focus can reach the invalid field.
- Actual: Visual error appears but is not announced.
- Impact: Screen reader users may not know how to proceed.

## Before submitting

Use the [free checklist](../templates/bug-report-checklist.md) and [Markdown template](../templates/bug-report.md). For annotated screenshots and offline exports, our proprietary [Bug Report Generator free beta](https://microtoolslab-delivery.microtoolslab.workers.dev/store) is optional. No purchase required.

Free for personal and commercial use.
