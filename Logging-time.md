# Logging time

Press the time in an issue's **Today** column, a day cell in [Week](Week), or **Log** on a
search result. The entry dialog opens for that issue and that day.

The dialog lists the day's entries for the issue, each with its duration, comment and
[push mark](Pushing-to-Jira#push-marks). Below the list:

1. Type a duration.
2. Optionally type what you worked on. This becomes the Jira worklog comment.
3. Press **Add entry**, or Enter in the comment box.

## Typing a duration

The field is forgiving. It always lands on a quarter hour.

| You type | You get | Why |
|---|---|---|
| `1:30` | 1:30 | A colon splits hours and minutes. |
| `45` | 0:45 | Without a colon, the last two digits are minutes… |
| `130` | 1:30 | …and anything before them is hours. |
| `800` or `0800` | 8:00 | |
| `90` | 1:30 | Minutes over 59 carry into hours. |
| `1h30` | 1:30 | Letters are ignored. |
| `7` | 0:15 | Anything above zero is at least a quarter hour. |
| `1:07` | 1:00 | Rounded to the nearest quarter hour. |
| `1:08` | 1:15 | |

**Careful with decimals:** `1.5` is read as `15`, so it gives 0:15, not 1.5 hours.

The field refuses more than 24:00, more than four digits, and more than two digits after a colon.
A refused value puts back what was there before.

ArrowUp and ArrowDown, or the − and + buttons, step by a quarter hour.

## Edit or delete an entry

Each entry has **edit entry** and **delete entry** buttons.

- **Edit** loads the entry into the form. Change the duration or the comment and press **Save**.
  The day and start time cannot be changed. An entry already in Jira is marked *edited since it
  was pushed* until you push again.
- **Delete** asks first. An entry already in Jira is deleted in Jira too, and removed here only
  once Jira confirms. There is no undo.
