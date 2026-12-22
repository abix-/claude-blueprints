---
name: onelog
description: "onelog, the operator's notebook (todo rows, daily page, changelog). Use to note, look up or track anything, and when starting or finishing work; covers /todo, /changelog and /done."
metadata:
  version: "4.0"
---
# onelog

The operator's notebook, replacing OneNote. Local only. The notebook is not
in git; the onelog app's code is (github.com/abix-/onelog, at
C:\code\onelog). Its backup is `rig backup run notebook`:
a consistent copy of the database plus the page folders, 7-Zip, encrypted,
kept on the Synology and uploaded to Google Drive. Its design is
`docs/backup.md` in that repo; run it before any change to many pages.
Root: `C:\onelog`. The `ONELOG` environment variable overrides it, but
nothing needs it set.

## Where the pages are

Every page is in one SQLite database, `<root>/notebook.sqlite`, kept by the
onelog app (`docs/schema.md` in the app repo, "Storage: SQLite"). Pages are
read and written only through the app's MCP tools (the `onelog` MCP server,
`http://127.0.0.1:31300/mcp`, there in every session while the app is open).
Never read, grep or write the database file. If the tools are not there,
onelog is not running: say so and ask the operator to open it.

| To | Tool |
|---|---|
| list sections, open one (its pages) | `list_sections`, `open_section` |
| list projects (name, status, folder) | `list_projects` |
| search every page | `search` |
| read a page, or only some of its headings, as Markdown | `read_markdown` |
| add items before, after or into one item, or at the end | `insert_item` |
| replace or take off one item | `set_item`, `remove_item` |
| add one paragraph, list item or heading at the end of a page | `append` |
| replace a page's whole content with Markdown | `write_markdown` (refused for a page with several boxes, images, files or diagrams) |
| read or replace a page's raw text | `read_page`, `write_page` (only when no other tool can make the change) |
| see a page's earlier widgets, put one back | `widget_versions`, `widget_revert` |
| set one field of a page: title, page_section, rank, status, a daily page's projects | `set_field` |
| make a section or a page from its template | `new_section`, `new_page` |
| today's daily page, made from the template when missing | `today` |
| move a page to another section, with its files | `move_page` |
| a project's features table | `features`, `set_feature`, `remove_feature` |
| a project's todo, or every project's | the todo tools (see Todo) |
| a project's roles | `roles`, `role`, `set_role`, `remove_role` (see Roles) |
| open a page in the window, see what it shows | `open_page`, `state` |

A page is named by its section and its name: section `projects`, page
`onelog`; a daily page is its date, `2026-10-09`.

A page's pictures and files stay on disk, in the page's folder under the
root: `<section>/<page>/` for a page with files, `daily/YYYY/` for daily
pages. `private/` is not in the database: NEVER read, list, or search
anything in it.

## Changing a page

Change the smallest part that does it: one item with `set_item` or
`insert_item`, not the whole page. These tools keep every added and edited
time right. Before `write_page`, read `docs/schema.md` in the app repo: it is
the authority on the page format, the page types and their fields. Never
invent a time.

## Rules

1. Names are lowercase with hyphens. No spaces.
2. Page names are unique across the whole notebook.
3. Dated pages (daily, troubleshoot) start with `YYYY-MM-DD`.
4. Work is project based. Every project gets a `type: "project"` page in the
   `projects` section (`new_page` in `projects`). Every GitHub repo is a
   project, named after the repo lowercased (list them with
   `gh repo list --limit 1000`). A project inside another repo (such as a
   game mod inside a mod framework) gets its own page named after its
   folder, with `parent` set to the repo's page and `folder` to its folder.
5. Links between pages are `[[page-name]]` in paragraph text.
6. Status fields take only these values: a project is active, paused, done or
   dropped; a troubleshoot page is open, fixed or gave-up.
7. A list page holds one table; its column names never change once set.
8. Each fact lives on one page. The daily page links to it, never copies it.
9. A new page type means updating this skill, `docs/schema.md` and the app
   first.
10. New pages start from the `templates` section's page for their type
    (`new_page` and `today` do this).

## Daily page

Records what was done that day, short bullets. All work is part of a project:
every `h2` heading's text starts with its project link, `[[project]]` or
`[[project]]: subject`, and the bullets are under it. A bullet that belongs
to another project goes under that project's heading. If no project fits,
create the project page first. Add every project with a heading to the page's
`projects` field.

The daily page always says what happened that day, and the full story lives
on the page it belongs to (a ride on its `bike-rides` page, a project's work
on its project page). Done the way Logseq and Roam Research journals do it,
and Zettelkasten's fleeting notes and the Bullet Journal's migration:

- When the page it belongs on is obvious, write the full story there from
  the start. The daily bullet is one sentence of what happened, then the
  link: `Biked to the Downtown Dunedin Craft Festival, met Molly:
  [[2026-10-11-downtown-dunedin-craft-festival-met-molly]]`.
- When it is not obvious, write it on the daily page as it is. When there
  is time, sort it: find the page it belongs on (or make it), move the words
  there as in Moving words from one place to another, then replace the daily
  bullets with the one sentence and link.
- A daily bullet is never a bare link. Reading only the daily page still
  tells what happened that day.

## When onelog is updated

onelog is updated when work starts and again when it is done, so it shows
the work in progress, not only what is finished. Never only at the end of a
batch.

- **Starting work.** Before the first change, the work is a row on its
  project's todo (`todo_add` if it is not there yet, in the Todo rules
  below), and today's daily page has a bullet under the project's
  heading saying what is starting, beginning `In progress:`. Work across
  several projects gets each project's heading and bullet as that project's
  work starts.
- **Finishing work.** When the row's Done when test passes: commit and push
  the code, then `todo_check` the row (it stays in its todo, completed);
  then the daily bullet is rewritten (`set_item`) to say what was done, with
  its commit, and loses `In progress:`.
- **Stopped part way.** The row stays open and the bullet says where the
  work stopped and what is left.
- **Picking up after a break or compaction.** Read today's daily page and
  the project's open rows first, and carry on from its `In progress:`
  bullet.
- Work goes on the daily page of the day its commits were made.

## Project page

Headings Goal, Current state, Decisions. Current state says what is true now
and the dates it was worked on; it is rewritten in place, never appended to.
Status and root-cause findings go there, never in a repo file or a todo row
(operator 2026-12-21).

Every project keeps a features table in its page's `features` field: each
feature the project needs, in a few words, with a score from 0 to 10 for how
done it is and a short note on where it stands. It covers the whole project,
not only the parts with open rows. The project's overall score is the mean,
and the app shows both under the title. A score is what the evidence shows,
not what was hoped. Update the table whenever the project's work changes it.

**10/10 has one definition everywhere (operator 2026-12-22):** it runs for 10
years, used daily by 1000 people, with no updates needed other than security
updates, and has no bugs. Anything short of that is below 10. Rate low when
uncertain.

A project's todo is its page's `todo` widget, kept through the todo tools by
the Todo rules below. Any page can hold a todo widget (a game character's
page, such as lotj/bex, holds its own). The Tasks view gathers every
project's rows, by `rank` then priority. Find a project's days with `search`
for `[[<name>]]`.

### Roles

A role is a role widget on a project page: the pages a session in that role
needs in its context, and what it may and may not do. The onelog mod
(`C:\code\onelog\mod`) starts a session in its project's default role, or in
none, and puts the role's pages in the context.

- `/role` shows the role, `/role <name>` switches it, `/role none` leaves it.
  The model's own tool `session_role` does the same, when the operator or an
  orchestrator says to switch.
- To change what a role gives or refuses, use `set_role` on the role or on
  the template page it uses; never edit the mod for it. Every field is in
  `docs/schema.md`, Role widgets.

## Todo

Every project's todo lives on its project page in onelog, not in the repo.
Read and change it only through these tools:

| To | Tool |
|---|---|
| a project's rows, lowest priority first | `todo` with `project` |
| every project's rows, by project rank then priority | `todo` with no project |
| add a row | `todo_add`: `project`, `priority`, `system`, `todo`, `done_when` |
| change a row | `todo_change`: `project`, `todo` (the row as it is), then any of `priority`, `system`, `new_todo`, `done_when` |
| check a row once its Done when test passes | `todo_check`: `project`, `todo` (`done: false` unchecks it) |
| show or hide a todo's checked rows | `todo_set`: `project` (or `section` and `page`), `show_completed` |
| take a row off: an open row the work no longer needs (superseded or wrong), or rarely a checked row (a checked row is the record) | `todo_finish`: `project`, `todo` |
| order the projects | `set_field`: section `projects`, `page`, field `rank`, `value` (1 first) |

The project is its project page's name: the repo name lowercased, or a
modforge mod's folder name. Each modforge mod has its own page and so its own
todo; cross-cutting work goes on the `modforge` page. A row is named by its
Todo text, which is unique in the project.

One todo, no moving (operator 2026-10-24: "when its done we just mark it as
complete ... filters that hide completed work ... boom one todo. no
moving"; "onelog should be the only record"). The checked row stays in its
todo with its completed time and is the record. It is never copied to a
changelog, a table or a repo file. A row the operator checked by hand is
finished the same way; nobody moves it.

### Todo rules

These rules govern every project's todo. Follow them exactly.

- Every row has exactly four parts: `Priority`, `System`, `Todo`, and
  `Done when`.
- A todo holds concrete tasks, and links to the docs that explain them.
  Nothing else: design, reasons and decisions go in the doc that owns the
  subject, status goes in Current state, and a table that has a source
  elsewhere is linked, not copied. The test for a line: can someone do it and
  check it off?
- Put a number from `1` through `100` in the Priority column. Lower numbers
  come first. Use the full range so the table shows real differences between
  tasks.
- Priority measures how quickly completing the row gets the project closer to
  its next shipped state. It does not measure alarm, age, code size, test
  status, or how easy the work looks.
- Priority `1` is any concrete task with the greatest direct effect on
  shipping. Multiple open rows may have priority `1` when each has that
  effect. Priority `100` is valid work with the least direct effect.
- Reassign priorities when the goal or todo changes. The first row is next
  unless the operator says otherwise.
- Put the actual system being changed in the System column, using its name
  from the codebase (crate, module, package, file). Do not use a generic
  category or a made-up name.
- The Todo is the instruction alone, with no checkbox in its text: `Do the
  thing`. The row's box shows its state: unchecked is open, checked is done
  and proven.
- The todo is the ordered work plan. Before changing source code, split the
  work into the concrete rows required to finish it.
- Each row is exactly one action that can be started, completed, and proved in
  one session.
- Each row must be independently executable as written. Completing it must
  leave production source compiling without temporarily adding a second path,
  partially implementing another row, or requiring an unlisted follow-up edit.
- Write the Todo cell as a direct instruction to change one behavior. Write
  the Done when cell as the one exact observable result that proves that
  instruction is finished. Partial work stays on the list.
- Use plain terms. Do not use vague tasks, invented language, unexplained code
  names, or design essays.
- A newly found issue gets a new prioritized row. Never enlarge the active
  row or create a nested or duplicate checklist.
- `Update the todo` means change affected rows only. Do not add status
  paragraphs, percentages, summaries, diaries, or evidence dumps.
- The Claude agent working a row finishes it, in this order: do the work; run
  the Done when test and see it pass; commit the code and push; `todo_check`
  the row. That is all. Never `todo_finish` it.

### When asked to show or change a todo (`/todo`)

Find the project: the page whose `folder` is the current repo or mod folder
(`list_projects`). The todo needs no commit: onelog saves it.

- `/todo` with no args: show the project's rows and ask what to change.
- `/todo add <description>`: `todo_add`. Ask for priority and system if not
  obvious from context.
- `/todo done <row>`: a design review, only when the operator types it. An
  agent working a row checks it itself, by the Todo rules above, and does not
  wait for approval (operator 2026-12-21). Before checking the row, read the
  project's design
  docs (`docs/design.md`, `docs/authority.md`, `docs/construction.md`, or
  whatever the project uses) and verify the row's "Done when" claim aligns
  with the documented design. Check for sabotage: new competing models,
  undocumented abstractions, or state changes beyond what the row describes.
  Report the alignment verdict and wait for operator approval. On approval,
  `todo_check` the row. Process one row at a time.
- `/todo reprioritize`: reassign priorities based on current state with
  `todo_change`.

## Moving words from one place to another

For notes, a doc, or a todo row that holds design or status. Copy, then
check, then delete: three separate steps, never two in one edit. The source
is the backup until the check passes.

1. Copy every word to the page or doc that owns the subject, with its dates.
2. Read the copy back and check that every line is there. By eye is not
   enough for more than a few lines.
3. Delete from the source only what passed. Words with no owner stay where
   they are and are reported.

Status is the one exception: fold it into Current state, replacing what is no
longer true, instead of copying it word for word.

## Changelog

Finished work is recorded once: as the checked row in its onelog todo, with
its completed time and proof (see Todo). No repo keeps a changelog file
(operator 2026-12-22: "we'll have release notes on releases, not a
development changelog"). What a version ships is written on its release, from
the finished rows. A fork keeps its upstream's changelog.

- `/changelog` with no args: show the project's checked todo rows (`todo`
  lists them after the open ones).
- `/changelog add <description>`: say that finished work is a checked todo
  row now, and offer to add and check the row.
- `/changelog show <date>`: the rows whose `done_at` is that day; the
  `todo` tool does not print times, `read_page` does.

## Privacy

Every page Claude reads is sent to Anthropic. Read only what the task needs.
Never open `private/`. Secrets belong in a password manager, not here.
