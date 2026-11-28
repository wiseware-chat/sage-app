# Getting started with Sage

Sage is a Markdown editor: one column of text, styled as you write, with a
sidebar on each side. This guide covers the basics. Every command is also in
the menu bar and in the command palette.

## Open a folder or a file

- **Cmd-O** opens a folder. Its Markdown files appear in the left sidebar;
  click one to open it.
- **Cmd-Shift-O** opens a single file.
- **Cmd-N** starts a new, untitled page.

The first time Sage reads a folder such as Documents, Desktop or Downloads,
macOS asks whether Sage may access it. Sage needs that access to show and
edit the files there.

## Write

Write Markdown as usual: `#` for a heading, `**bold**` (**Cmd-B**),
`*italic*` (**Cmd-I**). Sage styles the text as you type.

- Start a line with `- ` for a bullet, `1. ` for a numbered step, or
  `- [ ] ` for a task; `- [x] ` marks a task done.
- Indent an item to nest it: two spaces under a bullet, three under a
  numbered step.
- **Cmd-Z** undoes, **Cmd-Shift-Z** redoes.

## Save

- **Cmd-S** saves; a new page asks where to save it first.
- **Cmd-Shift-S** saves under another name.

Switching to another file keeps each page's unsaved text, and Sage keeps
unsaved text in a recovery file, so it is still there after a restart.
Closing the window while a page has unsaved text asks whether to save it.

## Find things

- **Cmd-Shift-P** opens the command palette: type part of a command's or a
  file's name, then press **Enter**. **Esc** closes it.
- **Cmd-F** finds text in the page. **Enter** goes to the next match,
  **Shift-Enter** to the previous one, and **Esc** closes the find bar.
- **Cmd-[** and **Cmd-]** go back and forward through the files you opened.

## The sidebars

**Cmd-\\** shows or hides the left sidebar, **Cmd-Shift-\\** the right one.

The left sidebar lists the folder's **Files**, and can switch to **Search**
(the text of every file), **Graph** (your notes and the links between
them) and **Changes** (uncommitted changes, when the folder is a git
repository). The right sidebar shows the page's **Outline**, its headings,
and its **Links**: the pages it links to and the pages that link to it.

Search, Graph and Links work in a *drive*: a folder that Sage indexes, marked
by a `.sage` folder inside it.

## Read, focus and present

- **Cmd-E** switches between reading, which hides the Markdown marks, and
  editing.
- **Cmd-Shift-F** turns focus mode on and off. It hides the sidebars and dims
  everything except the section you are writing in. Sections are separated
  by `---` lines.
- **Cmd-Shift-D** presents the page as slides; each `===` line starts a new
  slide. **Right** and **Left** turn slides, **Down** and **Up** step through
  a slide's sections, and **Cmd-Shift-D** again stops presenting.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| Cmd-O / Cmd-Shift-O | Open a folder / a file |
| Cmd-N | New page |
| Cmd-S / Cmd-Shift-S | Save / Save as |
| Cmd-B / Cmd-I | Bold / italic |
| Cmd-Z / Cmd-Shift-Z | Undo / redo |
| Cmd-F | Find in the page |
| Cmd-Shift-P | Command palette |
| Cmd-[ / Cmd-] | Back / forward |
| Cmd-\\ / Cmd-Shift-\\ | Left / right sidebar |
| Cmd-E | Reading or editing |
| Cmd-Shift-F | Focus mode |
| Cmd-Shift-D | Present |
| Cmd-, | Settings |
