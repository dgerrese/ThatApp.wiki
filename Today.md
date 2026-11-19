# Today

Today is the start page. It shows what you could log time on, and what you already logged today.

## Sections

- **Pinned** — issues you pinned, from every instance. See [Search and pins](Search-and-pins).
- **Logged today, not on your list** — issues with time today that are neither assigned nor
  pinned. It shows only when it has rows.
- **Assigned issues** — one card per instance, with a tally such as *3 issues · 6h 45m*. An issue
  is listed when it is assigned to you and its status is not Done. A pinned issue moves to Pinned
  and leaves its card.

**Refresh** re-reads the assigned issues and your pins from Jira.

"Today" is your date in the server's timezone (`THAT_TIMEZONE`), not your browser's.

## The table

| Column | What it does |
|---|---|
| Key | Opens the issue in Jira. |
| Summary | Cut short when long; hover or Tab to it to read it all. |
| Status | The Jira status. |
| Today | Time logged today. Press it to log time — see [Logging time](Logging-time). |
| Actions | Start or stop the [timer](Timer), and pin or unpin the issue. |

Press a column header to sort. Each press goes: sorted, reversed, unsorted. Today sorts largest
first; keys sort by project, then by number. The app remembers the sort per table.

## The rail

The dark rail on the left shows today's total, a bar split by instance colour, the
[timer](Timer), and the [push](Pushing-to-Jira) button. It also switches between Today and
[Week](Week).
