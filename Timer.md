# Timer

Press the play button on a row in [Today](Today) to start the timer on that issue. Only one timer
runs at a time.

While it runs, the rail shows the issue and the elapsed time, and the row's Today figure counts up
in green. The rail's stop button works from every view.

The timer runs on the server. Closing the tab or the browser does not stop it.

## Stopping

Stopping opens a dialog that shows how long it ran. You can:

- **Keep running** — close the dialog; nothing changes.
- **Log** the time rounded *down* to a quarter hour. If that is zero, this button reads **Discard
  run**.
- **Log** the time rounded *up* to a quarter hour. This is the default; Enter picks it.

The optional description becomes the Jira worklog comment.

Starting the timer on another issue while one runs asks you to stop the first one in the same way.

## Overnight

A timer left running past midnight is stopped at midnight of the day it started, the next time the
app looks at it. That time is logged on the start day exactly, without rounding. A run shorter than
a minute is dropped.
