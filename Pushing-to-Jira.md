# Pushing to Jira

Time you log stays in ThatApp until you push it. Pushing sends it to Jira as worklogs.

The rail shows how many entries wait, such as *3 entries to push*. Press **Push worklogs** on
[Today](Today) to push today, or **Push this week** on [Week](Week) to push the whole week. The
app asks first, with the number of entries, the total time and the number of sites.

Nothing is pushed automatically. Push at the end of the day, or before you submit your timesheet.

## What a push sends

- Entries that were never pushed.
- Entries edited since they were pushed. Their existing Jira worklog is updated. If someone
  deleted that worklog in Jira, a new one is made.

Pushing the same day again is safe: entries already in Jira and unchanged are skipped.

## When something fails

Each entry succeeds or fails on its own. A toast says what happened:

- *Pushed N entries.*
- *N of M entries could not be pushed* — with each issue and the reason. Press the push button
  again to retry only those.
- *…were pushed but could not be recorded here* — Jira took the time, but ThatApp did not save
  that fact. **Check the issue in Jira before you push again**, or the time is logged twice.

## Push marks

Entries, Week cells and day totals carry a mark for their state:

| Mark | Means |
|---|---|
| filled dot | not pushed |
| ring | edited since it was pushed |
| triangle | the last push failed |
| check (entries only) | pushed |
