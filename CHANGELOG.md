# Changelog

## 1.0.16 — 2026-12-31

Version 1.0.15 → 1.0.16.

- Waiting on me: click a project's row to fold or unfold its items; More has Collapse all and
  Expand all
- Waiting on me: each project's row shows how many items it has
- Waiting on me: while the page is open, projects keep their places after Mark done and other
  changes; Reread, or leaving the page and coming back, sorts them again

## 1.0.15 — 2026-12-31

Version 1.0.14 → 1.0.15.

- Waiting on me: each project's list now comes from the "Next steps for Ben" section of the
  status.md at its root. A project without that section is named in a short note instead
- Waiting on me: an item that wraps onto more than one line shows as one whole row, and Mark done
  removes all of its lines

## 1.0.14 — 2026-12-31

Version 1.0.13 → 1.0.14.

- Waiting on me: select an item and choose Add as task (or press Ctrl+T, or right-click) to add it
  to its project's tasks. More > Link to task adds it to a task you already have
- Waiting on me: a new Task column shows the status of an item's task, and More > Open task opens
  it on the project page
- Waiting on me: Mark done removes the item, and any lines under it, from the project's status
  file. Undo puts it back
- Waiting on me: a heading that names you in brackets, such as "Next steps (your name unless marked)",
  now counts as yours. Headings for settled decisions, such as "Decisions that still apply", no
  longer show as waiting on you

## 1.0.13 — 2026-12-29

Version 1.0.12 → 1.0.13.

- Library: Attach PDF copies a PDF into your library and links it to the paper. Choose the file, or
  drop it anywhere on an open paper. Your original file is only read, never moved
- Library: a paper's Attachments list shows file names instead of full links
- Tasks and notes: Delete, in projects and on the Lists page, now acts at once and offers Undo until
  you leave the project or list. There is no longer a question to confirm first
- Tasks: a late task says how late it is ("2026-12-26, 3 days late") and stays red when selected
- Home: press Ctrl+Enter to complete the selected task, or right-click it to complete, cancel,
  reschedule or move it. All but a move offer Undo
- Home: in a narrow window, task titles keep their room
- Shortcuts on every page: Ctrl+N starts a task, Alt+Left goes back, and Ctrl+1 to Ctrl+7 open the
  sidebar pages. Ctrl+F stays on the page or tab you are on
- Projects: the Tasks, Results and Submissions tabs show how many items need attention
- Projects: a shorter header, with less-used actions under More, and tabs that line up
- Waiting on me: the new name of the Portfolio page
- Settings: under General, set Text size to Large to make text bigger everywhere. Some pages then
  need a window wider than 1024 pixels
- Layout: column widths and panel sizes you drag are remembered on each computer
- Word: the Writing check page explains how to start, and shows an issue's buttons only when an
  issue is selected
- Small animations show where a deleted row, a chosen tab or the sidebar highlight went. They are
  off when Animation effects is off in Windows
- Accessibility: fields, tables and lists that had no name for screen readers now have one
- Fix: the due date calendar no longer squashes its month arrows
- Fix: a long journal name no longer makes the reviewer comments page too wide

## 1.0.12 — 2026-12-25

Version 1.0.11 → 1.0.12.

- Portfolio: a new page, after Projects in the sidebar, lists what waits on you across all your
  projects. It reads each project's status file (`docs/STATUS.md`, `STATUS.md`, `docs/PLAN.md`,
  `PLAN.md` or `docs/BACKLOG.md`, the first it finds) and shows the open items under headings such
  as Decisions, Owner or Questions for, and lines that start with "Decide"
- Portfolio: double-click an item to open its file, or choose More > Open on GitHub. The page updates
  within a few seconds when a status file changes. It only reads your files and never changes them

## 1.0.11 — 2026-12-23

Version 1.0.10 → 1.0.11.

- Library: the Map tab has a search box. Type a title, author, year, journal, DOI, citation key or
  tag to mark the matching papers on the map and fade the rest. The matches are listed beside the
  map, with the reason for any paper that is not on it. Ctrl+F goes to the box, and Esc clears it

## 1.0.10 — 2026-12-23

Version 1.0.9 → 1.0.10.

- Library: the new Related tab beside a paper lists the papers in your library closest to it, with
  the reason. Press "Look up links" once to fetch citation links from OpenAlex, which sends the DOIs
  of your papers. Nothing is looked up until you press it
- Library: a Map tab draws how your papers cite each other, for the whole library or one project
- Library: a Missing papers tab lists papers that yours often cite but your library doesn't have.
  Add them, or hide the ones you don't want
- Projects: research projects get a Matrix tab, one table with the notes of all linked papers. Search,
  filter and sort it, edit notes in place, copy the table, or export it to Word with a reference list
- Projects: a Paper check tab reads your paper in Word before you submit and lists what to fix, with
  a way to each place in the document. "Look up retractions" sends the DOIs of the cited papers to
  Crossref and lists retractions and corrections
- Projects: research projects get a Results tab. Pick a number in an Excel or CSV file and put it in
  your paper. When the file changes, CALCIFER shows which numbers are out of date and can update them
  in Word. Your results files are only read, never changed
- Projects: research projects get a Submissions tab for journals, rounds, dates and decisions. Paste
  a decision letter to split it into comments, write a response to each, and export the response
  letter to Word
- Library: two computers can edit different notes of the same paper without losing either edit
- Search: "Search all text" also finds reviewer comments and your responses

## 1.0.9 — 2026-12-23

Version 1.0.8 → 1.0.9.

- Library: drag over text in a paper's PDF and press Highlight to keep it. The new Highlights tab
  lists what you marked, with a comment and the printed page. The PDF itself is not changed
- Word: put a highlight into your document as a quote with its citation and page, from the
  Highlights tab or the citation bar. One Undo removes both
- Library: Import from Zotero also brings in highlights and underlines made in Zotero's PDF
  reader, with their comments. Import again to add newer ones; changes you made in CALCIFER stay
- Search: "Search all text" also finds highlights, by quote or comment

## 1.0.8 — 2026-12-22

Version 1.0.7 → 1.0.8.

- Search: press Ctrl+K and choose "Search all text" to find words inside your PDFs, paper notes,
  project notes and tasks
- Search: a PDF result opens at the matching page with the words marked, and "Back to Search"
  returns to your results
- Search: PDFs are read in the background after CALCIFER starts, so the first results may be
  incomplete. The index stays on your computer. Scanned PDFs without text can't be searched

## 1.0.7 — 2026-12-17

Version 1.0.6 → 1.0.7.

- Settings: combine Appearance and Startup into a General tab, shown first

Drafted from commit messages by the publish workflow.

## 1.0.6 — 2026-12-17

Version 1.0.5 → 1.0.6.

- Hide the navigator's Active section on Settings too

Drafted from commit messages by the publish workflow.

## 1.0.5 — 2026-12-17

Version 1.0.4 → 1.0.5.

- Show a note's tasks as a styled table; docs and screenshots
- Fix type check and format for note tasks
- Add tasks from the notes tab with Ctrl+T
- Keep single-line fields at 30 px with any font
- Line up buttons, headings and fields on the project page

Drafted from commit messages by the publish workflow.

## 1.0.4 — 2026-12-15

Version 1.0.3 → 1.0.4.

- Implement backup retention policy for primary YAML files; prune old backups after writes
- eanign

Drafted from commit messages by the publish workflow.

## 1.0.3 — 2026-12-13

Version 1.0.2 → 1.0.3.

- Separate the sidebar's Active list from the destinations; hide it on Home (#42)

Drafted from commit messages by the publish workflow.

## 1.0.2 — 2026-12-12

Version 1.0.1 → 1.0.2.

- Let a project's next action be one of its tasks (#41)
- Make the Home rail resizable and remember the window layout (#40)
- Run release source checks beside the Windows build (#39)

Drafted from commit messages by the publish workflow.

## 1.0.1 — 2026-12-12

Version 1.0.0 → 1.0.1.

- Skip rebuilding the Home deadlines ledger when nothing changed
- Speed up project refresh with batched index reads
- Show the project brief's status, type, stage and priority as tags
- Open tasks and notes with a single click
- Let the Home Active roster fill the right rail's height

Drafted from commit messages by the publish workflow.

## 1.0.0 — 2026-12-11

Version 0.6.1 → 1.0.0.

A redesign of the desktop app. Your projects, lists, references and settings carry over
unchanged.

- **Home is now a "Next" ledger.** It lists each active project's next action and every open
  task, grouped Overdue, This week, Later and No date, with an Active roster beside it. One line
  of figures replaces the four summary cards. Enter or double-click on a next action opens the
  project with its Next action field ready to edit.
- **Faster navigation.** The sidebar adds an Active list of your active projects and lists, and
  a **Go to** field at the top filters projects, lists and references as you type (Ctrl+K).
- **Project brief.** Every project tab now shows the project's name, status, stage, priority,
  an editable **Next action**, a one-line Git summary and Open folder. The Overview tab is laid
  out in two columns.
- **Fewer buttons.** Each page has one main action; the rest move into a **More** menu, the
  right-click menu and keyboard shortcuts. On task tables: Enter edits, Ctrl+Enter completes,
  Delete asks first, and Ctrl+Up / Ctrl+Down move a task.
- **No pop-up dialogs.** Errors, notices and delete confirmations now appear in place, as
  banners and inline confirm bars. Each list also shows its own loading, empty and error states.
- **Status bar.** The bottom of the window shows the current page's figures and its latest
  time stamp, such as "Saved" or "Library loaded".
- **New look.** Warm neutral colours with flame orange as the one accent. The accent colour
  setting is gone; Light, Dark and System modes stay. Keyboard focus, selected rows and field
  borders are easier to see.
- **Word add-in.** The Citations tab is laid out in two columns with no nested scrolling.
  Quick Cite chips no longer have a remove button: Backspace removes the selected chip, or the
  last one.
- **Settings** opens on Locations. Back buttons read "Back to Projects" and "Back to Library".

## 0.6.1 — 2026-12-05

Version 0.6.0 → 0.6.1.

- Word bibliographies now put each entry in its own paragraph with Word's Bibliography style,
  so every entry gets a hanging indent and paragraph spacing. Existing bibliographies keep
  working; insert a new one to get the paragraph layout.
- CSL styles can opt in to parentheses around parenthetical citations
  (`calcifer:parenthetical-prefix` / `-suffix`), for house styles that put the year in brackets.
- Library tab: fewer buttons. **Import from Zotero** now also copies attachments, and the
  CSL JSON import/export buttons are gone.

## 0.6.0 — 2026-12-04

Version 0.5.2 → 0.6.0.

- Fix ruff format check failing CI
- Implement import functionality for CSL citation styles and enhance related UI components
- Enhance UI for Library and Word add-in tabs on small screens
- Fix race condition in `test_one_global_reference_can_link_to_multiple_projects` to ensure consistent test results
- Implement resizable panes for Lists tab and enhance splitter handle visibility
- Set default project list sorting to ascending by name and add corresponding test
- Adjust artifact retention days based on dry run input in publish workflow

Drafted from commit messages by the publish workflow.

## 0.5.2 — 2026-11-05

Version 0.5.1 → 0.5.2.

- Fix default priority for new tasks and adjust banner visibility in TaskEditor

Drafted from commit messages by the publish workflow.

## 0.5.1 — 2026-11-02

Version 0.5.0 → 0.5.1.

- Implement autosave feature for notes and update UI components accordingly

Drafted from commit messages by the publish workflow.

## 0.5.0 — 2026-10-29

Version 0.4.9 → 0.5.0.

- Add calendar view for outstanding tasks on Home page
- Refactor test suite for improved performance and readability
- Enhance notes tab with resizable boxes and improved layout management

Drafted from commit messages by the publish workflow.

## 0.4.9 — 2026-10-28

Version 0.4.8 → 0.4.9.

- Wrap task and list button rows so narrow windows do not clip button text

Drafted from commit messages by the publish workflow.

## 0.4.8 — 2026-10-28

Version 0.4.7 → 0.4.8.

- Word citations: stop repeated "reload the document" errors after switching to another Word document or reopening one

## 0.4.7 — 2026-10-27

Version 0.4.6 → 0.4.7.

- Move tasks between projects and lists
- Settings: start CALCIFER at Windows sign-in and keep it running in the system tray when the window is closed

## 0.4.6 — 2026-10-24

Version 0.4.5 → 0.4.6.

- Ship a pinned Pandoc 3.12.1 with the Windows release
- Use the newest Pandoc found and warn when it renders Chicago slowly
- Drop redundant mobile tests
- Halve test-suite runtime by removing idle waits and repeat Chicago renders

Drafted from commit messages by the publish workflow.

## 0.4.5 — 2026-10-24

Version 0.4.4 → 0.4.5.

- Task status filter: checkboxes for used statuses, Done hidden by default
- Update project stage to maintenance and refresh updated_at timestamp

Drafted from commit messages by the publish workflow.

## 0.4.4 — 2026-10-24

Version 0.4.3 → 0.4.4.

- Project Overview scrolls when the window is short, so the Coauthors table stays readable instead of being squeezed.
- "Short name" is now "Paper Title" and appears only on research projects. Existing values are kept.
- The phone task list shows each project's full name.
- Settings > Workspace is renamed Locations; the summary row is gone and the fields have tooltips.

## 0.4.3 — 2026-10-24

Version 0.4.2 → 0.4.3.

- Implement Word writing task pane with loopback HTTPS server (ADR-018)
- feat: Implement Word writing checks in an Office.js task pane
- feat: add support for narrative citations in CALCIFER

Drafted from commit messages by the publish workflow.

## 0.4.2 — 2026-10-24

Version 0.4.1 → 0.4.2.

- Document the Word add-in page and record ADR-017
- Merge Word and Writing pages into one Word add-in page
- Record approved decisions for the Word add-in page merge
- Plan merging Word and Writing pages into one Word page

Drafted from commit messages by the publish workflow.

## 0.4.1 — 2026-10-23

Version 0.4.0 → 0.4.1.

- Double-click a column header to sort: on a project's Tasks tab (task, status,
  priority, category or due date) and in both Home tables (outstanding tasks and active
  projects). On tables with a **Sort by** selector, the selector follows along. Tasks
  can now also be sorted by category.
- The due-date picker shows every day number again, and its month/year header now
  matches the rest of the app.
- Sidebar navigation items are slightly larger and easier to read.

## 0.4.0 — 2026-10-23

Version 0.3.0 → 0.4.0.

- A CALCIFER tab in Word. Choose **Install Word add-in** at the bottom of CALCIFER's
  Word page, then restart Word.
- A quick citation bar: choose **Add/Edit Citation** on the Word tab or press
  Ctrl+Alt+Shift+F11 in Word, type to find references, and press Enter to insert the
  citation at the cursor.
- Settings > Appearance: choose System, Light or Dark, and an accent colour (flame
  orange, blue, green, teal, purple or rose). Changes apply at once and are remembered
  on each computer.
- On a project's Overview, Description and Coauthors are separated by a divider you
  can drag to give either more room.
- On a project's References tab, **Add from library** lists matches as you type
  instead of showing the whole library.

## 0.3.0 — 2026-10-23

Version 0.2.14 → 0.3.0.

- A refreshed look: flatter tables, clearer buttons, and coloured labels for task and
  project status and priority. The app follows the Windows light or dark setting,
  including the title bar.
- The sidebar shows the CALCIFER flame and name at the top. Home opens with counts of
  active projects, open tasks, overdue tasks, and tasks due this week, and overdue
  dates are shown in red.
- Settings has a single heading above its Updates and Workspace tabs.
- On a project's Tasks tab and on the Lists page, **New** sits beside the filters,
  task buttons stay disabled until a task is selected, and Ctrl+Up / Ctrl+Down move
  the selected task.

## 0.2.14 — 2026-10-22

Version 0.2.13 → 0.2.14.

- Project pages no longer show the empty Activity tab.

## 0.2.13 — 2026-10-16

Version 0.2.12 → 0.2.13.

- Faster startup: the window no longer waits for a full reference-library scan, and the
  Library page reads reference files in parallel.
- Only one CALCIFER window runs per data folder; launching again brings the open
  window to the front.
- Project and list task views share a filter bar: filter by title, category, and
  status, and sort tasks.
- The home page's open-task count includes tasks from non-archived lists.

## 0.2.12 — 2026-10-11

Version 0.2.11 → 0.2.12.

- Enhance task navigation: implement double-click functionality for tasks and owners, save pending edits, and update UI behavior
- Enhance task editor synchronization: update status handling, improve autosave behavior, and refine UI elements
- Implement task autosave feature and update UI components for clarity

Drafted from commit messages by the publish workflow.

## 0.2.11 — 2026-10-10

Version 0.2.10 → 0.2.11.

- Rename Home's "Upcoming deadlines" to "Outstanding tasks" and include open tasks
  without a due date, listed after dated tasks.
- Add a "Sort by" selector to the Home task table: due date or priority.
- Simplify task statuses to In progress, Deferred, Done, and Cancelled. New and
  reopened tasks start as In progress. Existing Backlog and Next tasks load as In
  progress and Blocked tasks as Deferred; files are updated on the next save.
- Suggest stages that match the project's type; changing the type refreshes the
  list, and a saved stage that is not in the list is kept.
- Task tables: remove the Order column (Move up/down remain) and rename "Note" to
  "Linked note".

## 0.2.10 — 2026-10-09

Version 0.2.9 → 0.2.10.

- Add general to-do lists for tasks that belong to no project (administration,
  teaching, personal). A new Lists page after Projects creates, renames, archives, and
  restores lists and edits their tasks. Lists are stored in the shared data folder, so
  they appear on every computer that shares it.
- Show list task deadlines alongside project deadlines on Home; double-click a row to
  open its list.
- Show general lists under a "Lists" heading on the phone task page, editable the same
  way as project tasks.

## 0.2.9 — 2026-10-09

Version 0.2.8 → 0.2.9.

- Add coauthor management features: merge details across projects and suggest previous coauthors
- Optimize project opening speed by reusing ProjectDetailView and enhancing task editor initialization
- Update project name and description across documentation and code

Drafted from commit messages by the publish workflow.

## 0.2.8 — 2026-10-09

Version 0.2.7 → 0.2.8.

- Add initial tasks configuration to tasks.yaml
- Fix worker-thread double delete and hang on quit
- Pass Pandoc a local copy of the CSL style
- Refresh STATUS.md after merges and skip Windows-only tests off Windows
- Reorganize repository into folders and add direct installer link
- Add Zotero integration and enhance Word citation handling
- Implement background loading for library and project references
- feat: implement Zotero attachment migration plan and UI integration
- docs: record UGOS setup for phone tasks (ADR-013 step 7)
- feat: add phone task HTTP server (ADR-013 step 3)
- feat: add phone task page (ADR-013 step 4)
- feat: add NAS container files and setup guide for phone tasks (ADR-013 steps 5-6)
- docs: fix the phone task server contract before parallel work
- feat: add Qt-free task service for phone editing (ADR-013 step 2)
- docs: record that offline phone editing is not needed
- docs: propose phone task editing via NAS web server (ADR-013)
- feat: Update project metadata and structure in project.yaml

Drafted from commit messages by the publish workflow.

## 0.2.7 — 2026-10-08

Version 0.2.5 → 0.2.7.

### Changes in 0.2.7

- Projects → **Find moved projects…**: after moving many project folders at once,
  choose the folder they now live in. CALCIFER adds every project inside it, follows
  projects that moved there, and offers to forget old locations that no longer exist.
  No files are moved or deleted.
- With a shared folder, **Remove** and moving a project now correctly forget the old
  location in the shared project list.
- The in-app updater now checks the public CALCIFER repository. Installed versions up
  to 0.2.6 need this version installed once with the setup program; later updates
  arrive through **Settings → Check for updates**.

No data format changes from 0.2.6. This is an unsigned personal Windows x64 build.

### Changes in 0.2.6

- Optional shared folder for using CALCIFER on more than one computer, for example a
  NAS. Set `CALCIFER_SHARED_DIR` (such as `Z:\Calcifer-Data`) to keep the reference
  library, the list of registered projects, and the writing profile there. Each
  computer keeps its own search index and rebuilds it from the shared projects when
  CALCIFER starts.
- If CALCIFER is still open on another computer using the same shared folder, you are
  warned before it opens. If the shared folder cannot be reached, CALCIFER explains
  this instead of opening with local copies.
- To set it up, close CALCIFER on every computer, copy the library folder from
  `%LOCALAPPDATA%\Calcifer` into the shared folder, and set the variable on each
  computer, for example `setx CALCIFER_SHARED_DIR Z:\Calcifer-Data`.

Without `CALCIFER_SHARED_DIR`, behavior is unchanged. No data format changes from 0.2.5.
This is an unsigned personal Windows x64 build.

## 0.2.5 — 2026-10-07

First public release: 0.2.5.

- Projects → **Add folder…** no longer opens a pop-up window to name a new project.
  For a folder without CALCIFER metadata, a bar below the project list asks for the
  name; press **Start project** or Enter. Errors from adding a folder show in the
  page's status line.

No data format changes from 0.2.4. This is an unsigned personal Windows x64 build.
