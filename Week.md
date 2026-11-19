# Week

Week shows a grid of every issue with time in one week, Monday to Sunday, with a total per issue
and per day. Use the arrows to move a week back or forward, and **This week** to come back.

## The grid

- Press a cell to open the entry dialog for that issue and day — see [Logging time](Logging-time).
  This is how you log time on a past day.
- Cells and day totals carry [push marks](Pushing-to-Jira#push-marks). A pushed cell has no mark.
  Failed marks clear on the next Refresh, Fetch or change of week.
- An empty cell shows *—*.

## Adding a row

To log time on an issue that has no row yet, type in the **Add a ticket to this week** search. Pick a result to add
its row, then press a day to log time. A row you add stays only until you leave the view, unless
you log time on it. Each result can also be pinned.

## Refresh and Fetch

- **Refresh** re-reads ThatApp's own data. It does not contact Jira.
- **Fetch worklogs** brings in the worklogs you logged in Jira for this week, for example through
  Jira's own screens. It adds missing entries and updates unchanged ones. It never deletes an
  entry, and never overwrites an entry with edits you have not pushed — a toast names those.

## Pushing

**Push this week** in the rail pushes every day of the shown week. See
[Pushing to Jira](Pushing-to-Jira).
