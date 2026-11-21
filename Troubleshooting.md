# Troubleshooting

## "Executable doesn't exist at .../chromium_headless_shell-NNNN"

The installed Playwright wants a browser build that isn't in `~/.cache/ms-playwright`. This often happens after another project on the same machine ran a newer `playwright install`, which replaced the build this repo uses. Install the build this repo's Playwright version needs:

```bash
npx playwright install chromium
```

## "Expected to fail, but passed"

A test pinned with `test.fail` now passes, so the staging defect it pins has probably been fixed. Check the behaviour by hand, then remove `test.fail` and its comment. See [Pinning a known defect](Writing-Tests#pinning-a-known-defect).

## Every test fails at login, or nothing runs after auth-setup

The other projects depend on `auth-setup` (user panel) or `admin-auth-setup` (admin panel). If login times out, nothing that depends on it runs. Staging outages show up this way, so open the app in a browser first. If it works there, force a fresh login by removing the saved sessions:

```bash
rm -f artifacts/.auth/*.json
```

## Admin specs fail with a pointer to the README

`admin_url` in `config/qa.properties` or `e2e/test-data/admin-userdata.json` is missing. `npm test` runs the admin projects too. Either add both, as the README describes, or run the user panel projects by name.

## A test is skipped

Read the skip reason in the report. Usually the account doesn't offer that view or tab, or an optional config value isn't set. Neither is a failure.

## A password reset failed halfway

`e2e/test-data/pending-password.json` holds the password staging may already have accepted. The README's password-reset note explains how to recover before running anything else.

## Watching or replaying a run

```bash
HEADED=1 npx playwright test e2e/specs/admin/users/create-user-smpp.spec.ts --project=admin
```

```bash
npx playwright show-report artifacts/playwright-report
```

```bash
npx playwright show-trace artifacts/test-results/<test-folder>/trace.zip
```

In the last command, replace `<test-folder>` with the failed test's folder under `artifacts/test-results/`. Traces, screenshots and videos are kept for failed tests only.
