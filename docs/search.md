# Search syntax

Start typing in the file list to filter the current folder. The search box shows what you type.
Press Down to move into the results or Esc to clear the filter. To jump to names by their first
letters instead, turn off **Filter as you type** in **Settings › Search**.

Ctrl+F opens the search box with your default scope when the box is empty. Press Alt+Down to
choose a scope (this folder, subfolders or the whole computer) and filters in the panel below it.
Each scope lists names that contain the words as typed. Open "Similar results" to see names that
contain the letters in order (`rprt` for `report`). These appear automatically when nothing matches
as typed. Start with `'` (`'report`) for exact matches only. You can also type and combine filters.

| Filter | Example | Meaning |
| --- | --- | --- |
| `type:` | `type:image;video`, `type:folder` | Kind of file: folder, document, image, audio, video, archive, code, app |
| `ext:` or `*.` | `ext:pdf;docx`, `*.png` | File extension |
| `size:` | `size:>10mb`, `size:1mb..10mb`, `size:large` | File size (`empty`, `tiny`, `small`, `medium`, `large`, `huge`, `gigantic` as in Everything) |
| `dm:` | `dm:today`, `dm:7d`, `dm:2026-11`, `dm:>2026-01-01` | Date modified: a keyword, the last N hours/days/weeks, or a date range |
| `tag:` | `tag:work`, `tag:work,later`, `tag:"to do"` | Has any of these tags; `tag:work tag:later` has both |
| `file:` / `folder:` | `folder: photos` | Only files or only folders |
| `folder\name` | `docs\report` | Name inside a folder whose name matches `docs` |
| `content:` | `content:"due date"` | Text inside files, including PDF and Office documents (this folder and subfolders) |

Wildcards work as in File Explorer, in every scope: `*` stands for any run of characters (or none)
and `?` for exactly one, and the pattern covers the whole name, in any case. `report*` finds names
that start with "report", `a*b` names that start with "a" and end with "b", `*.png` every PNG, and
`*.*` everything (also names without a dot).

With filters but no name (`ext:pdf dm:7d`), results are listed newest first. Date keywords also work
in the interface language (今天, 本周, 本週…). On the whole computer, what you open often ranks higher;
turn it off or clear it in Settings › Search.
