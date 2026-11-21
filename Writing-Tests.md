# Writing Tests

## Layout

| Folder | Holds |
| --- | --- |
| `e2e/pages/<area>/` | Page objects for one UI area: `login`, `dashboard`, `sms`, `app-push`, `reports`, `users`, `admin`. |
| `e2e/pages/components/`, `e2e/pages/admin/components/` | Widgets that several pages share, such as the listing, data table, side nav and the admin user form. |
| `e2e/specs/<area>/` | Specs, in the same areas as the pages. `specs/admin/write/` holds the only admin specs that save anything. |
| `e2e/fixtures/` | `test-fixtures.ts` for the user panel and `admin-fixtures.ts` for the admin panel. They hand page objects and API clients to specs. |
| `e2e/utils/` | Plain functions: config, auth state, API helpers, write guards, dates, random data. Nothing here imports from `pages/`. |

## Page objects

- One class per screen (`*.page.ts`), dialog (`*.dialog.ts`) or shared widget (`*.component.ts`).
- No shared base class. Use inheritance only for a real "is a" relationship, never just to share click and fill wrappers.
- A page exposes its components and dialogs as public readonly members instead of pass-through methods. The SMS list screens, for example, expose `ListingComponent` as `page.listing`.
- Locators are `private readonly` fields. Specs call page methods and never touch a locator.
- Methods read as user intent, such as `usersPage.openEdit(username)` or `createUserPage.form.tickEnableSmpp()`. Keep smaller step methods for negative tests that need to stop halfway.
- An error message shown on a screen belongs to that screen's class.
- Specs get page objects from fixtures and never construct them. A new page object is registered in the fixture file in the same commit.

## Locators

Much of the user panel still uses XPath carried over from the Selenium suite. For new or touched code, prefer role, label, text and test-id locators where the app exposes them.

In the admin panel, labels don't point at their inputs: each label's `for` holds its own text. So admin form fields are found by id, which is the field name from the form schema (`#smpp_username`), or by the container around the label.

## Check against the API, not fixed numbers

Staging data changes all the time, so lists, reports and searches are checked against what the page sent and what the API returned. That covers the request's parameters and the columns, rows and totals in the response. Hard-coded counts break within a day.

Specs that call an API directly use a fixture with the saved session:

- `api` for the user panel sends the token as a Bearer header, as in `api.get('/api/v1/settings')`.
- `adminApi` for the admin panel sends the raw token without a Bearer prefix.

## Accounts and config differ

Report views, tabs and traffic vary from one account to another. When the account doesn't offer something, skip the test with a reason instead of failing it:

```ts
test.skip(!user, 'No qa_auto_ user to open.');
```

Specs that need an optional config value, such as `app_push_device_token` or `official_email_domain`, skip without it in the same way.

## Test titles

When a test plan exists, a title starts with the plan's case ID, such as `ADM-02 keeps the SMPP fields locked until Enable SMPP is ticked`, so results map back to the plan.

## Pinning a known defect

When staging gets something wrong, write the test for the correct behaviour and mark it as expected to fail. The comment says what is wrong and when to remove the mark. In the block below, replace the angle-bracket parts with the defect and the behaviour under test.

```ts
// Known defect: <what staging does wrong>. This passes while the defect exists and fails once
// it's fixed: then remove test.fail.
test('<the correct behaviour>', async ({ createUserPage }) => {
  await createUserPage.open();
  test.fail(true, '<one line on what staging does>');

  await createUserPage.form.expectSmppFieldsEditable(false);
});
```

`test.fail` turns any failure after it into a pass, so a broken locator would look like the defect still being there. Call it only after the setup steps, or do the setup in a `beforeEach`, so a broken step there still fails the test.

Once the defect is fixed, the run reports **Expected to fail, but passed**. Confirm the fix by hand, then remove `test.fail` and the comment in the same commit.

## Keeping read-only specs read-only

Staging is shared, and admin changes reach every account on it. Most specs must not save anything, even when they click Save to see what the page would send.

- **`blockWrites(page)`** in `e2e/utils/write-guard.ts` aborts every API request that isn't a GET and returns the blocked requests with their JSON bodies, so the test can check the payload.
- **Click without waiting.** A page's `save()` waits for the server's answer, which never comes once the request is aborted. Use a `clickSave()`-style method that only clicks, then poll the blocked list.
- **App Push uses `blockPushSends(context)`.** It routes on the browser context, and those specs block service workers, because a page-level route once let a request through. Do the same for any form whose leaked request would create something real.

The full pattern for checking a blocked save:

```ts
test('ADM-02 sends no SMPP values when Enable SMPP is unticked before Save', async ({ page, createUserPage }) => {
  const blocked = await blockWrites(page);
  await createUserPage.open();
  await createUserPage.form.enterSmpp({
    username: 'qaunticked',
    shortcode: '56789',
    allowedIps: '192.0.2.10',
    maxTransmitterSessions: 3,
    maxReceiverSessions: 2,
    maxTransceiverSessions: 4,
  });
  await createUserPage.form.untickEnableSmpp();

  await createUserPage.clickSave();

  await expect.poll(() => blocked.length, { message: 'requests Save sent' }).toBe(1);
  expect(blocked[0]).toMatchObject({ method: 'POST', path: expect.stringMatching(/\/api\/v1\/users$/) });
});
```

## Specs that do write

Specs that write run only on demand, behind a flag: `ADMIN_WRITE=1` (the `admin-write` project), `APP_PUSH_SEND=1` and `RESET_PASSWORD=1`. The README lists what each one leaves on staging.

- Name test records so they can't be mistaken for real ones: `qa_auto_<timestamp>` for users and templates, `QAT...` for sender IDs, `qa_auto_push_<timestamp>` for App Push campaigns.
- Clean up through the API in an `afterEach` where the app allows deletes, so a failed test leaves nothing behind.
- Turn retries off for a spec whose writes can't be undone, so a failure can't create a duplicate: `test.describe.configure({ retries: 0 })`.
- Use documentation-only values for anything that could reach a real system, such as `192.0.2.10` (RFC 5737) for allowed IPs and `example.com` for email addresses.
