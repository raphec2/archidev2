# ArchiDev2 user guide

ArchiDev2 is a native Linux (Qt) window that keeps two AI coding CLIs, a project shell, a file
explorer and a tabbed Notes + Editor side by side. You select text in one pane and click a button
to insert it into another pane. **ArchiDev2 never presses Enter for you**, so you always see the
text in the destination prompt before you submit it.

This guide describes the native Qt app on `main`. The older WezTerm implementation is
historical; see [Earlier implementation](#earlier-implementation).

Contents

1. [Install and build](#1-install-and-build)
2. [Launch a project](#2-launch-a-project)
3. [First-run project setup](#3-first-run-project-setup)
4. [The workspace layout](#4-the-workspace-layout)
5. [Files explorer and file actions](#5-files-explorer-and-file-actions)
6. [Notes and editor tabs](#6-notes-and-editor-tabs)
7. [Route text between panes](#7-route-text-between-panes)
8. [Copy and paste](#8-copy-and-paste)
9. [Select and scroll in the AI panes](#9-select-and-scroll-in-the-ai-panes)
10. [New sessions and Resume](#10-new-sessions-and-resume)
11. [Project settings (`.archidev2.ini`)](#11-project-settings-archidev2ini)
12. [Known limitations](#12-known-limitations)
13. [Troubleshooting](#13-troubleshooting)

The screenshots come from a disposable demo project. **In the screenshots, the Consultant and
Developer panes run a small stand-in program, not a real AI**. That keeps the images free of real
conversations and account details. With Codex or Claude Code the panes show those CLIs instead.

---

## 1. Install and build

**You need:**

- Linux with an X11 desktop. It has been used on Ubuntu with Cinnamon. Wayland has not been
  tested.
- At least one interactive AI CLI on your `PATH`. The defaults are `codex` (Consultant) and
  `claude` (Developer). Other CLIs can be added as profiles ([§11](#11-project-settings-archidev2ini)).
- The build packages `cmake`, `g++`, `qtbase5-dev` and `libqtermwidget5-1-dev`.

**Build from source:**

```sh
git clone https://github.com/raphec2/archidev2.git
cd archidev2
sudo apt install cmake g++ qtbase5-dev libqtermwidget5-1-dev
cmake -S spikes/qt -B build/qt-spike
cmake --build build/qt-spike --parallel
```

The executable is `build/qt-spike/archidev2-qt`. Nothing is installed system-wide, and nothing
third-party is vendored.

> Ubuntu's QTermWidget package metadata refers to a `libutf8proc` file the distribution does not
> ship. The CMake file works around it. If linking still fails, `sudo apt install libutf8proc-dev`.

**After pulling changes**, rebuild with the same `cmake --build` command. A window that is
already open keeps running the code it started with until you close and reopen it.

### Optional: the `ad2` command and desktop launcher

`spikes/qt/install-launcher` installs a short command, a menu entry and, optionally, a desktop
icon. All three use this checkout's build.

```sh
# "ad2" command + "ArchiDev2" menu entry + desktop icon, with ~/src/myapp as the usual project
spikes/qt/install-launcher --desktop-icon ~/src/myapp

# remove only the files the installer created
spikes/qt/install-launcher --uninstall
```

The usual project must already have a `.archidev2.ini`. Launch it once directly (see below)
first. Use `--name CMD` to install under a different command name. The installer writes only
under your home directory:

| File | Purpose |
|---|---|
| `~/.local/bin/ad2` | the command (a copy of `spikes/qt/archidev2-launch` with two paths filled in) |
| `~/.local/share/applications/archidev2-ad2.desktop` | the **ArchiDev2** menu entry |
| `~/Desktop/archidev2-ad2.desktop` | the desktop icon, only with `--desktop-icon` |

Re-run the installer after updating the checkout if `archidev2-launch` changed. Dialogs need
`zenity` (installed with Cinnamon; otherwise `sudo apt install zenity`).

---

## 2. Launch a project

A *project* is the folder the Developer AI and the Project Shell work in. Each launch opens a
new, independent window.

**Directly:**

```sh
./build/qt-spike/archidev2-qt ~/src/myapp      # a project that already has .archidev2.ini
./build/qt-spike/archidev2-qt .                # the current directory
```

**With the launcher:**

| You run | What opens |
|---|---|
| `ad2` | the usual project (a folder picker if you installed without one) |
| `ad2 ~/src/other` | that project |
| `ad2 --choose`, the **ArchiDev2** menu entry, or the desktop icon | a folder picker |
| Menu entry → right-click → **Open *usual* directly** | the usual project, no picker |

In the folder picker, **Enter** on the highlighted usual project goes *into* that folder. Press
**Enter** again, or click **OK**, to open it. **Ctrl+L** lets you type a path. **Escape** opens
nothing.

The launcher detaches the window from the terminal, so closing the terminal does not close
ArchiDev2. If the app stops within its first 1.5 seconds (for example, because the INI points at
a missing folder), the launcher shows the app's message, in a dialog when started from the menu.

**Command-line options** (they also pass through `ad2`):

| Option | Effect |
|---|---|
| `--consultant-dir PATH` | Consultant working directory; saved to the INI |
| `--consultant-profile NAME` | Consultant AI profile, this launch only |
| `--developer-profile NAME` | Developer AI profile, this launch only |
| `--shell PROGRAM` | Project Shell program, this launch only |

Example: try Codex as the Developer for one session without changing the project's settings:

```sh
ad2 --developer-profile Codex ~/src/myapp
```

---

## 3. First-run project setup

ArchiDev2 keeps all settings for a project in **`<project>/.archidev2.ini`**. The first time you
open a folder that has no INI, ArchiDev2 needs one answer: the **Consultant directory**. That's
the folder the Consultant AI starts in, for example a folder of briefs and notes that sits outside
the code.

Choose one of these:

- **Pass it on the command line** (works anywhere):

  ```sh
  ./build/qt-spike/archidev2-qt --consultant-dir ~/consulting/myapp ~/src/myapp
  ```

- **Answer the terminal prompt.** Run without `--consultant-dir` from a terminal. ArchiDev2 asks:

  ```text
  ArchiDev2 first run for /home/you/src/myapp
  Consultant working directory (where the consultant AI starts): ~/consulting/myapp
  ```

  `ad2 ~/src/myapp` asks the same question, with Tab completion. An empty answer cancels and
  creates nothing.

- **Use the desktop picker.** Choose a folder without an INI. A dialog names the INI it will create
  (**Cancel** is the default). Click **Set Up…** and pick the Consultant directory.

ArchiDev2 then writes the INI with explanatory comments and opens the window. The status line
names the INI it used. The INI may contain machine-specific paths. Add `.archidev2.ini` to the
project's `.gitignore` if it should stay local.

**If something is missing**, the app exits with a message instead of guessing:

| Situation | Message | Exit |
|---|---|---|
| Project folder does not exist | `archidev2: project: no such directory: …` | 2 |
| `--consultant-dir` does not exist | `archidev2: --consultant-dir: no such directory: …` | 2 |
| No Consultant directory and no terminal to ask in | writes the template, then prints the exact command to run | 3 |
| Project folder is not writable | `archidev2: project directory is not writable: …` | 4 |

**Optional next step:** to keep Notes as a real file, set `notes_file=` in the INI
([§6](#6-notes-and-editor-tabs)).

---

## 4. The workspace layout

![The ArchiDev2 window. Top left: the Files explorer showing the demo project's src folder, beside the Consultant terminal. Top right: the Developer terminal. Bottom left: the Notes and Editor area with Notes, main.c and parser.c tabs, parser.c showing line numbers and syntax colouring. Bottom right: the Project Shell. A status line runs along the bottom.](images/overview.png)

*The whole window, with a demo project. Files (top left) shows the Project root. Two files are
open in editor tabs beside the pinned Notes tab. Both AI panes run a stand-in demo program.*

| Area | Where | Runs in | Purpose |
|---|---|---|---|
| **Files** | top left, beside Consultant | — | browse the Consultant or Project folder; open, insert or copy files |
| **Consultant** | top, left of centre | the Consultant directory | an AI for reviewing, planning, advising |
| **Developer** | top right | the project | an AI that changes the code |
| **Notes / Editor** | bottom left | — | a pinned Notes tab plus one tab per opened file |
| **Project Shell** | bottom right | the project | your shell for builds, tests and Git |
| **Status line** | bottom edge | — | what the last action did, and any warning |

Each pane has a header naming it and what runs there, for example `DEVELOPER   Claude · new
session @ /home/you/src/myapp`. The pane with keyboard focus gets a bright blue border.

**Above each pane** are its own controls:

- Consultant and Developer: a **profile dropdown**, **New Session**, **Resume…**, then that pane's
  routing buttons. Consultant also has **Hide Files** / **Show Files**.
- Notes / Editor: routing buttons, then **Open Notes**, **Save**, **Reload**, **Find**, and the
  file type and `Ln, Col` on the right.
- Project Shell: **Restart Shell**, then its routing buttons.

**Resize** any boundary by dragging the splitter between panes. **Hide Files** gives the
Consultant terminal the full width. Both are saved to the INI when the window closes.

---

## 5. Files explorer and file actions

The Files explorer shows one of two **roots**:

- **Consultant**: the Consultant directory.
- **Project**: the launched project.

![Two views of the Files explorer side by side. Left: the Consultant root is active and shows a briefs folder and notes.md. Right: the Project root is active and shows docs, src (expanded, with parser.h selected), tests and Makefile. Each view has the root switch and up-arrow on the first row, and Open, File actions and a sort button on the second.](images/files-roots.png)

*The same Files pane with the Consultant root (left) and the Project root (right). The header
names the active root.*

### Browse

| To | Do this |
|---|---|
| Switch roots | Click the root that is not active. It reopens at the folder and selected file you left. |
| Go back to the top of a root | Click the root that is already active. |
| Expand a folder | Click its arrow, or double-click it. |
| Go up one folder | Click **↑**. In the Project root it stops at the project folder and is disabled there. The Consultant root can walk up to `/`. |
| Change the sort order | Click **⇅**: name A→Z or Z→A, modified newest or oldest, size largest or smallest. Folders always come first. Each root remembers its own sort. |

Example: you are in Project → `src` with `parser.c` selected. You click **Consultant** to read a
brief, then click **Project** again. Files is back in the same folder with `parser.c` still
selected.

Browsing never changes any terminal's working directory. When the pane is narrow, the root
buttons shorten to `Cons.` / `Proj.`.

### Open a file

Double-click a file, or select it and click **Open**. It opens in its own editor tab
([§6](#6-notes-and-editor-tabs)). If it's already open, its tab is shown instead. Opening the
configured notes file shows the Notes tab.

### File actions

Select a file, then click **File actions ▾**:

![The File actions menu open below the Files toolbar. Its items are: Insert file contents in Consultant prompt, Insert file contents in Developer prompt, Insert file path in Shell, and after a separator, Copy file path. The file "release notes.txt" is selected in the tree.](images/file-actions-menu.png)

*File actions for the selected file. Nothing in this menu presses Enter or runs anything.*

| Action | What happens |
|---|---|
| **Insert file contents in Consultant prompt** | The file's text is inserted into the Consultant prompt, not submitted. |
| **Insert file contents in Developer prompt** | The same, into the Developer prompt. |
| **Insert file path in Shell** | The absolute path is typed at the shell prompt, not run. It's single-quoted when it contains spaces or shell characters, so `docs/release notes.txt` becomes `'/home/you/src/myapp/docs/release notes.txt'`. |
| **Copy file path** | The absolute path goes to the system clipboard. |

Example: to ask the Developer about a log file, select `build.log`, choose **Insert file
contents in Developer prompt**, then type your question after it and press Enter yourself.

Limits on inserting contents:

- Only text files: UTF-8 without NUL bytes. Binary files are refused (`Not a UTF-8 text file`).
- Up to **256 KB**. Larger files are refused; open them in the editor instead.
- Above **16 KB**, ArchiDev2 asks first. **Cancel** is the default.
- Contents items are disabled for folders. Path items work for folders too.
- Trailing line breaks are removed, so the insert can never submit the prompt.

---

## 6. Notes and editor tabs

The bottom-left area has a tab bar. The first tab is always **Notes**. Every file you open gets
its own tab after it.

![The Notes and Editor area. The header reads "EDITOR parser.c, unsaved changes" with the full path. The tab bar shows Notes and parser.c with an unsaved-changes dot. Line 12 of parser.c has been edited and the find bar at the bottom is searching for "len", showing "2 of 3".](images/editor-tabs-find.png)

*An edited file tab: the `●` marks unsaved changes in both the tab and the header. The find bar
(Ctrl+F) shows match 2 of 3. The routing buttons above apply to the active tab.*

### The Notes tab

Notes is a pinned tab with an amber label. It can't be closed or replaced, and it word-wraps.

- **Without a notes file** (the default), Notes is a scratch buffer. You can type and route text
  into it, but it can't be saved. ArchiDev2 asks before discarding its contents when the window
  closes.
- **With a notes file**, Notes loads that file at startup, and **Save** (Ctrl+S) writes it.
  Set it in the INI:

  ```ini
  [workspace]
  ; a relative path resolves against the Consultant directory
  notes_file=notes.md
  ```

  **Open Notes** loads the file into the Notes tab. If it doesn't exist yet, it offers to create
  it.

### File tabs

File tabs use a fixed-width font, line numbers, a current-line highlight and basic syntax
colouring. Colouring covers C-family languages, Python, shell, JSON, Markdown, HTML/XML and
`#`-comment config files. It is approximate, and is skipped for files over 1 MB. Two open files
with the same name show their folder, for example `main.cpp — src`.

| To | Do this |
|---|---|
| Save the active tab | **Save** or **Ctrl+S** |
| Re-read the file from disk | **Reload**. If the tab has unsaved changes, it asks first. |
| Find text | **Find** or **Ctrl+F**, type, then **Enter**/**F3** for next, **Shift+Enter**/**Shift+F3** for previous. **Aa** toggles match case. **Esc** closes the bar. |
| Close the active file tab | the tab's **✕**, or **Ctrl+W** |

### How state is shown

- `●` on a tab, and `● unsaved changes` in the header: edits not yet saved. The header also counts
  other unsaved tabs, for example `(1 other tab(s) unsaved)`.
- **Red tab label** and `⚠ changed on disk` in the header: the file changed or was deleted
  outside ArchiDev2, for example by the Developer AI or `git checkout`. This is checked when you
  switch tabs, move the cursor, or return to the window.
- The window title names the active document and ends with `*` when it is unsaved.

### Safety checks

- Opening refuses folders, unreadable files, non-UTF-8 or NUL-containing files, and files over
  **8 MB**.
- **Save** writes atomically and keeps the file's final newline.
- If the file changed on disk since you opened or saved it, **Save** asks *"Overwrite it with
  this tab's version?"*. **Cancel** is the default.
- Closing a tab with unsaved changes asks **Save / Discard Changes / Cancel**. Closing the window
  asks once per unsaved tab, and **Cancel** keeps the window open.

There is no Save As or find-and-replace. Open tabs are not restored after a restart.

---

## 7. Route text between panes

Routing is the main interaction:

1. Select text in a pane.
2. Click a button **above that same pane**. The label names the destination.
3. The text is inserted at the destination's prompt or cursor, and keyboard focus moves there.
   **Nothing is submitted.**
4. Read or edit the text there, then press Enter yourself.

![The full window just after routing. Line 12 of parser.c is selected in the editor, the "→ Developer" button above the editor is highlighted, and the same line now appears at the Developer pane's prompt, not submitted. The status line reads "Sent 36 chars from EDITOR parser.c to DEVELOPER - not submitted, scrolled to its prompt".](images/routing.png)

*Routing line 12 of `parser.c` to the Developer. The text waits at the Developer prompt, and the
status line confirms what was sent and that it wasn't submitted.*

### Which buttons each pane has

Each pane's buttons read **only that pane's selection**. A selection somewhere else is never
used, even if several panes have text selected at once.

| Source pane | Its buttons |
|---|---|
| Consultant | **→ Notes**, **→ Shell**, **Developer →** |
| Developer | **← Consultant**, **→ Notes**, **→ Shell** |
| Notes / Editor | **→ Consultant**, **→ Developer**, **→ Shell**, and **→ Notes tab** (only while a file tab is showing) |
| Project Shell | **→ Consultant**, **→ Developer**, **→ Notes** |

### Examples

- **Ask the Developer about a line of code:** select it in an editor tab and click
  **→ Developer**. The status line says `Sent 36 chars from EDITOR parser.c to DEVELOPER - not
  submitted, scrolled to its prompt`. Type your question around it and press Enter.
- **Get a second opinion:** select the Developer's answer and click **← Consultant**.
- **Keep a decision:** select it in either AI pane and click **→ Notes**. It's inserted at the
  Notes cursor, replacing any text selected in Notes, and the Notes tab is shown even if a file
  tab was active.
- **Report a test failure:** select the error in the Project Shell and click **→ Developer**.
- **Run a suggested command:** select it in an AI pane and click **→ Shell**. Check it at the
  shell prompt, then press Enter.

### Details worth knowing

- Routing from the editor uses the **active tab**. The status line names it: `from NOTES` or
  `from EDITOR main.cpp`. Routing never writes into a file tab; only Notes receives text.
- If the source has no selection, nothing is sent and the status line says `Nothing selected in
  CONSULTANT` (or the pane concerned).
- Trailing line breaks are removed before inserting into a terminal. Interior line breaks are
  kept. When the destination program supports bracketed paste, the text arrives as one paste.
- Inserting more than **16 KB** into a terminal asks first (**Cancel** is the default). This
  catches selections dragged across many screens by accident.
- The destination is scrolled to its prompt before and after the insert, so the text is visible
  even if that pane was scrolled up.
- If the destination doesn't redraw within 1.5 seconds, a warning follows: `… has not redrawn
  since the insert - it may be busy, scrolled, or showing a dialog. Check its prompt before
  pressing Enter`. See [Known limitations](#12-known-limitations) for when this happens.
- Routing never uses the desktop clipboard.

---

## 8. Copy and paste

### In the Consultant and Developer panes

| Keys or action | Effect |
|---|---|
| **Ctrl+C** with text selected | copies the selection to the system clipboard; the AI is not interrupted |
| **Ctrl+C** with nothing selected | sends an interrupt (as in a normal terminal), for example to stop a running reply |
| **Ctrl+V** | pastes clipboard text at the prompt, not submitted |
| **Ctrl+Shift+C** / **Ctrl+Shift+V** | copy / paste, as above |
| **Right-click** | a menu with **Copy selection** and **Paste** |

![Right-click menu in the Consultant pane. One line of the transcript is highlighted, and a small menu with two items, Copy selection and Paste, is open beside it.](images/terminal-context-menu.png)

*Right-click in an AI pane offers only Copy selection and Paste. Copy is enabled when text is
selected, Paste when the clipboard has text.*

Because **Ctrl+C** copies whenever something is selected, click once in the pane to clear the
selection before you press Ctrl+C to interrupt.

### In the Project Shell

The shell behaves like a normal terminal: **Ctrl+C** interrupts, and **Ctrl+Shift+C** /
**Ctrl+Shift+V** copy and paste. Avoid dragging text onto the shell; see
[Known limitations](#12-known-limitations).

### In Notes and editor tabs

Standard text-editing keys apply: **Ctrl+C**, **Ctrl+X**, **Ctrl+V**, **Ctrl+A**, **Ctrl+Z**.

### Pasting never submits

Pasting into any terminal drops trailing line breaks, so a paste can't press Enter for you.
Interior line breaks are kept. In the Project Shell, a modern bash keeps a multi-line paste at
the prompt until you press Enter, but a shell without bracketed paste may run earlier lines as
they arrive. A drop is not a paste: the AI panes refuse drops
([§9](#9-select-and-scroll-in-the-ai-panes)), and the Project Shell types dropped text raw
([§12](#12-known-limitations)).

---

## 9. Select and scroll in the AI panes

These apply to the Consultant and Developer panes. The Project Shell uses standard QTermWidget
behaviour.

| To | Do this |
|---|---|
| Scroll the history | mouse wheel (3 lines per notch), **Shift+wheel** for a page, or **Shift+PgUp/PgDn/Home/End** and **Shift+Up/Down** |
| Select text | drag with the left button |
| Select more than one screen | drag past the top or bottom edge and hold. Scrolling speeds up the longer you stay outside the pane. |
| Select across many screens without moving the mouse | press the left button, turn the wheel, then release. The selection follows each wheel step. |
| Check how much you selected | look at the status line after releasing, for example `CONSULTANT: 12 line(s), 640 chars selected` |

Example: to send a long Codex answer to the Developer, press at the end of the answer, hold the
button and roll the wheel up to its start, release, and click **Developer →**. If it's over
16 KB, ArchiDev2 asks first.

**Dragging always selects.** Pressing on text that is already highlighted and dragging starts a
new selection from where you pressed, just as it does anywhere else. A click on highlighted text
clears it. Nothing is sent to the AI.

**The AI panes don't accept drops.** If you drag selected text from Notes, an editor tab or
another application, or a file from a file manager, onto the Consultant or Developer pane, the
drop is refused. The status line says to use the routing buttons or Ctrl+V, and the text stays
where it was. A drop would otherwise send each line break as Enter, and even a file name can
contain one. To give an AI a file path, copy the path and paste it with Ctrl+V.

**Codex needs `--no-alt-screen`.** The INI template's Codex profile passes it. Without it, Codex
draws on the terminal's alternate screen, which has no scrollback: you can't select beyond the
visible pane, and the status line says so. The AI panes keep 20,000 lines of history.

**Copied Codex text has line breaks at the pane width.** Codex wraps paragraphs itself, so the
terminal can't tell its wrapping from real line breaks.

**Resizing a pane clears the selection.** Codex reprints its transcript at the new width.

---

## 10. New sessions and Resume

### Start a new conversation

1. Optionally pick a different profile in the pane's dropdown. The pane shows `Applies on New
   Session or Resume`. The running session is untouched.
2. Click **New Session** and confirm (**Cancel** is the default).

Only that pane restarts; the other panes keep running. If the profile's program can't be found,
the status line says `executable not found … session unchanged`, and the current session keeps
running. Starting a session with a profile chosen in the dropdown saves it as that pane's profile
in the INI.

**Restart Shell** does the same for the Project Shell.

### Resume an earlier conversation

Resume continues a Codex or Claude Code conversation after a crash or restart. It uses the CLI's
own history; ArchiDev2 stores nothing about conversations.

1. Click **Resume…** above the Consultant or Developer pane.
2. The dialog lists conversations that CLI recorded **for this pane's folder** (Consultant: the
   Consultant directory; Developer: the project), most recently active first.
3. Type in the filter box to narrow by title, first prompt or session ID.
4. Click a row to see its details and the exact command that will run.
5. Click **Resume Selected Conversation**, or double-click the row.

![The Resume dialog for the Consultant. An introduction explains that resuming ends the current session and submits nothing. Below a filter box, three demo conversations are listed with last-active time, title, first prompt, start time and session ID. The second row is selected and the detail area shows its title, first prompt, times, and the command that will run.](images/resume-dialog.png)

*The Resume dialog. The three rows are demo records created for the screenshot. The detail line
shows the exact command that will run for the selected conversation.*

What to expect:

- **Nothing is preselected**, and pressing Enter does nothing, so you can't resume by accident.
  **Cancel** leaves the current session running.
- The pane restarts with `codex resume <profile arguments> <id>` or `claude <profile arguments>
  --resume <id>`. No prompt is typed or submitted.
- The pane header shows `resumed <id>` instead of `new session`.
- **Copy Resume Command** copies the equivalent `cd <folder> && …` line, for use in another
  terminal.
- Close the conversation anywhere else it is open first; ArchiDev2 can't detect that.
- Claude Code may ask you to trust the folder before it continues.

Resume works for any profile whose program file is named `codex` or `claude`, including custom
profiles with extra arguments. For other programs, the status line says Resume isn't supported.

**Claude Code deletes conversations older than 30 days by default**, and those can't be resumed.
To keep them longer, raise `cleanupPeriodDays` in `~/.claude/settings.json`.

---

## 11. Project settings (`.archidev2.ini`)

Everything ArchiDev2 remembers lives in `<project>/.archidev2.ini`. There is no settings window,
and nothing is stored in your home directory. Edit the file in any text editor, for example from
the Project Shell (`nano .archidev2.ini`). Files does not show hidden files, so the INI doesn't
appear there.

Your edits take effect the next time you open the project. ArchiDev2 keeps your comments when it
writes to the file.

### What the keys mean

The first-run template contains these keys, with comments explaining each section:

```ini
[workspace]
consultant_directory=/home/you/consulting/myapp
notes_file=

[roles]
consultant_profile=Codex
developer_profile=Claude

[profiles/Codex]
program=codex
arguments=--no-alt-screen

[profiles/Claude]
program=claude
arguments=

[shell]
program=
arguments=-l

[explorers]
visible=true
root=consultant
consultant_current=
consultant_sort=name_asc
consultant_allow_above_start=true
project_current=
project_sort=name_asc
project_allow_above_start=false

[layout]
top_consultant=55
top_developer=45
consultant_files=24
consultant_term=76
bottom_editor=68
bottom_shell=32
```

| Key | Meaning |
|---|---|
| `workspace/consultant_directory` | where the Consultant AI starts, and the Consultant root in Files |
| `workspace/notes_file` | file shown in the Notes tab. Blank means scratch Notes. A relative path resolves against the Consultant directory. |
| `roles/consultant_profile`, `roles/developer_profile` | the `[profiles/…]` each AI pane starts with |
| `profiles/NAME/program` | the program to run: a name on `PATH`, or an absolute path |
| `profiles/NAME/arguments` | comma-separated arguments, for example `run, qwen3` |
| `shell/program`, `shell/arguments` | the Project Shell. A blank program means `$SHELL`, falling back to `/bin/bash`. |
| `explorers/visible` | whether Files is shown (Hide/Show Files) |
| `explorers/root` | the active root: `consultant` or `project` |
| `explorers/*_current` | where each root was left. An invalid value falls back to the root. |
| `explorers/*_sort` | `name_asc`, `name_desc`, `modified_newest`, `modified_oldest`, `size_largest` or `size_smallest` |
| `explorers/*_allow_above_start` | whether **↑** may walk above that root |
| `layout/*` | splitter sizes, in percent |

Keep comments on their own lines that start with `#`. Text after a value on the same line becomes
part of the value.

### Add another AI CLI

An AI profile is just a name, a program and an argument list. Add a section, then pick it in a
pane's dropdown and click **New Session**:

```ini
[profiles/Gemini]
program=gemini
arguments=

[profiles/LocalQwen]
program=ollama
arguments=run, qwen3
```

These are examples; nothing checks how a CLI behaves in a terminal. Bare program names are
looked up on `PATH`, and absolute paths are used as given. No shell is involved. A profile whose
program isn't found shows as `(not installed)` in the dropdown. Problems, such as an empty
`program=` or a duplicate name, are reported in the status line at startup. Built-in `Codex` and
`Claude` profiles are added for any name the INI doesn't define.

### When ArchiDev2 writes to the INI

The first run creates the whole file from the template. After that, ArchiDev2 writes only when
the window closes normally. It re-reads the file, updates only these keys, and leaves everything
else as you wrote it:

- always: `[layout]`, `explorers/root`, and each root's `*_current` and `*_sort`;
- `explorers/visible`, if you clicked **Hide Files** or **Show Files**;
- `consultant_profile` / `developer_profile`, if you started a **New Session** or **Resume**;
- `consultant_directory`, if you launched with a different `--consultant-dir`.

Because of this, an edit you make to one of those keys while the window is open is overwritten
when it closes. Edit them with the window closed. If two windows are open on the same project,
the last one closed wins. `--consultant-profile`, `--developer-profile` and `--shell` are never
saved, and neither are editor contents or open tabs.

---

## 12. Known limitations

- **Text inserted while a CLI shows its own dialog can be lost.** For example, when Codex shows
  its "Update available" prompt at startup, it ignores input until you dismiss the prompt.
  ArchiDev2 can't see such dialogs. It warns when the pane doesn't redraw after an insert, but a
  CLI that redraws anyway won't trigger the warning. Dismiss startup prompts before routing.
- **The Project Shell still accepts dragged text.** Unlike the AI panes, dragging highlighted
  text within the shell, or dropping text onto it from Notes or another application, types that
  text at the prompt. It is not wrapped as a paste, so each line break in a multi-line drop acts
  as Enter. A dropped file arrives as its quoted path. Dragging text out of Notes also removes it
  from Notes (Ctrl+Z brings it back). Use **→ Shell** or Ctrl+Shift+V instead.
- **Right-click in an AI pane offers only Copy selection and Paste.**
- **Shift+click can't extend a terminal selection**, a limitation of QTermWidget's API.
- **Copied Codex paragraphs contain line breaks at the pane width.**
- **The Files view's top folder changes only with ↑ and the root buttons.** Subfolders expand in
  place; you can't make a subfolder the top of the view.
- **Files does not show hidden files**, and does not track renames of a file open in a tab. A tab
  whose file disappears turns red, and Save recreates the file at the old path.
- **Editor:** no Save As, no find-and-replace, no language server, approximate colouring. Tabs
  can't be reordered, and open tabs aren't restored after a restart.
- **The Developer and Shell always run in the launched project.** Only the Consultant directory
  is configurable.
- **A literal `$` can't be passed in a profile's program or arguments.** QTermWidget expands
  `$VAR` itself; ArchiDev2 warns in the status line.
- **Resume** lists only the pane's own folder, and can't tell whether a conversation is open
  elsewhere.
- **Dialogs are modal.** While a confirmation or Resume dialog is open, the rest of the window
  waits.
- **Wayland, and very large files near the 8 MB limit, have not been tested.**

---

## 13. Troubleshooting

| Symptom | What to check |
|---|---|
| An AI pane is empty and the status line says `executable not found` | The CLI isn't on the `PATH` ArchiDev2 sees. Desktop sessions don't read `~/.bashrc`, so the `ad2` launcher loads nvm's default Node when nvm isn't loaded yet. When launching `archidev2-qt` directly, start it from a terminal where `codex` / `claude` work, or give the profile an absolute `program=` path. |
| `consultant_directory in … : no such directory` | The folder moved. Fix `consultant_directory=` in the INI, or relaunch with `--consultant-dir`. |
| You routed text but don't see it | Read the status line. If it warns `has not redrawn`, the CLI may be showing a dialog. Dismiss it, check the prompt, and route again if needed. |
| A drag won't select past the edge of the Codex pane | Add `--no-alt-screen` to the Codex profile's `arguments`, then **New Session**. |
| Files opens at `/` or an unexpected folder | Click the active root button to return to its top. The folder you leave is saved on close. |
| A conversation is missing from Resume | Check that you opened Resume in the pane whose folder the conversation used. Claude Code conversations older than 30 days may have been deleted. |
| The window still behaves like an older version | Rebuild, then close and reopen the window. |

---

## Earlier implementation

ArchiDev2 began as a WezTerm-based tool. Its files (`bin/`, `lib/`, `wezterm/`, `scripts/`,
`examples/`, `tests/`) remain in the repository for reference and are not used by the native
app. In particular, `scripts/check-dependencies` and `examples/config.example` describe the
WezTerm version. The [historical README](https://github.com/raphec2/archidev2/blob/56529e0/README.md)
documents it.

For implementation notes, design decisions and the test record of the native app, see the
[native Qt technical notes](../spikes/qt/README.md).
