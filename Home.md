# messaging-platform-playwright-e2e

Playwright and TypeScript end-to-end tests for a web messaging platform: the user panel (login, dashboard, SMS, App Push, reports, Account MIS) and the admin panel.

Setup, the local config files, the npm scripts and what each spec writes on staging are in the [README](https://github.com/ajaajahmad/messaging-platform-playwright-e2e#readme). It stays the one place for those, so this wiki doesn't repeat them.

This wiki covers how the suite is written and how to work on it:

- [Writing Tests](Writing-Tests): folder layout, page objects, locators, checking against the API, pinning known defects, and keeping read-only specs from writing.
- [Troubleshooting](Troubleshooting): what common failures mean and what to do about them.
