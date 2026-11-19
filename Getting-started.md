# Getting started

Once the app runs (see [Install](Install)), open it. Today says **No Jira instances yet** — press
**Open Settings**, or the gear in the left rail at any time.

## Add a Jira instance

An *instance* is one Jira Cloud site. Add one for each site you log time on. Press **Add an
instance** and fill in:

- **Name** — anything you like; it labels the site everywhere in the app.
- **Site URL** — `https://<something>.atlassian.net`. Only the scheme and host are kept.
- **Account email** — the email you sign in to that site with.
- **API token** — make one at
  [id.atlassian.com → API tokens](https://id.atlassian.com/manage-profile/security/api-tokens).
  Use an unscoped token, or a scoped one with `read:jira-user read:jira-work write:jira-work`.
  Without `write:jira-work` your issues still list, but pushes fail.

The token is stored encrypted and never shown again. When you edit an instance later, leave the
token blank to keep the stored one.

Every save checks the credentials with Jira. If Jira refuses them, the save fails and says why.

Each instance gets a colour, in the order you added them. That colour marks its issues in every view.

## Check, edit or remove an instance

Each instance in Settings has three buttons: **test connection**, **edit instance** and **remove
instance**. A test shows *Connected · HH:MM* or the error. The result is not stored, so a reload
shows *Not tested* again.

**Removing an instance deletes its pinned issues and all time logged against it.** This cannot be
undone. Worklogs already in Jira stay in Jira.

## Theme

Under **Appearance**, pick **Dark**, **Light** or **System**. System follows your operating system
and is the default. The choice is kept per browser.

Next: [Today](Today).
