# Winc User Manual

This manual applies to Winc 0.3.601 and later. Unless noted otherwise, shortcuts follow the default IntelliJ IDEA keymap and are written as macOS shortcut (Windows and Linux shortcut). To switch to the VS Code or Eclipse keymap, or to change individual shortcuts, go to Settings → Shortcuts. Appendix A lists the shortcuts of common commands.

<a id="ch-start"></a>

## Where to Start

| What you want to do | Chapter |
| --- | --- |
| Install Winc and open it for the first time | [Chapter 2, Installation and First Launch](#ch-2) |
| Learn the parts of the window and the status bar | [Chapter 3, The Interface](#ch-3) |
| Open files, switch tabs and jump to places | [Chapter 4, Opening Files and Finding Content](#ch-4) |
| Find and replace text across files | [Chapter 5, Finding and Replacing](#ch-5) |
| Edit, save and resolve external changes | [Chapter 6, Editing and Saving](#ch-6) |
| Write and preview Markdown, documents and images | [Chapter 7, Markdown and Previews](#ch-7) |
| Manage folders and files | [Chapter 8, Folders and Files](#ch-8) |
| Use Git | [Chapter 9, Git](#ch-9) |
| Use the terminal, remote hosts and WSL | [Chapter 10, Terminal](#ch-10) and [Chapter 11, Remote Hosts and WSL](#ch-11) |
| Format code and use language servers | [Chapter 12, Formatting and Language Servers](#ch-12) |
| Change the appearance, shortcuts and other settings | [Chapter 13, Personalization](#ch-13) |
| Use Winc from the command line | [Chapter 14, Command Line](#ch-14) |
| Solve a problem | [Chapter 15, Frequently Asked Questions](#ch-15) |
| See recently added features | [Chapter 16, Recently Added Features](#ch-16) |
| Install, use and write plugins | [Chapter 18, Plugins](#ch-plugins) |
| Look up all commands and settings | [Appendix B, All Commands](#ch-appendix-b) and [Appendix C, All Settings](#ch-appendix-c) |
| Look up config.json and run.json | [Appendix D, config.json](#ch-appendix-d) and [Appendix E, run.json](#ch-appendix-e) |
| Look up a shortcut | [Appendix A, Common Shortcuts](#ch-appendix) |

<a id="ch-1"></a>

## 1. About Winc

Winc is a cross-platform desktop editor for plain text and code, available on Windows, macOS and Linux. It is built with Rust and CPUI, a user interface library developed by the project. It starts quickly and stays responsive with large files.

- **Editing.** Multiple cursors, column selection, find and replace, split panes, code folding, bookmarks, and Vim mode for the editor, previews, the file tree and the Git log.
- **Syntax highlighting.** Common programming languages, markup languages, and data and configuration formats are highlighted without a language server.
- **Formatting.** Whole files can be formatted with external tools such as rustfmt, Prettier, Black, Ruff and gofmt.
- **Previews.** Markdown (including math and Mermaid diagrams), images, SVG, PDF, LaTeX, Word documents and spreadsheets can be previewed, and you can switch back to the source at any time.
- **Git.** Side-by-side diffs with word-level highlighting, all uncommitted changes in one tab, staging by hunk, committing by line, push and pull, a commit graph, and line-by-line blame.
- **Projects.** A file tree, Go to File, and project-wide search that respects `.gitignore`.
- **Terminal.** A built-in terminal with split panes and tab groups. It loads the Python virtual environment of the project automatically.
- **Remote.** Edit, search, format and use Git and the terminal in folders on Linux, macOS and Windows hosts over SSH. On Windows, folders inside WSL distributions can also be opened.
- **Appearance.** More than ten built-in light and dark themes, custom themes in JSON, and complete English and Simplified Chinese interfaces.

Git, the terminal, SSH remote and the language server are optional modules. You can turn each one on or off under Settings → Modules.

&nbsp;

**Winc is free and open-source software. If it is useful to you, you can support its continued development on the [sponsor page](/sponsor).**

<a id="ch-2"></a>

## 2. Installation and First Launch

<a id="s-2-1"></a>

### 2.1 Install Winc

Download Winc from the [winc.si download page](https://winc.si/downloads) or from [GitHub Releases](https://github.com/DEEIX-AI/Winc/releases).

| Platform | Requirements | Packages |
| --- | --- | --- |
| macOS | macOS 11 or later, Apple silicon or Intel | Disk image, Homebrew |
| Linux | x86_64 or ARM64, glibc 2.28 or later, X11 or Wayland | AppImage, deb, rpm, Arch repository |
| Windows | Windows 10 1809 or later, x86_64 or ARM64 | NSIS, MSI, portable ZIP, winget, Scoop |

- **macOS.** Open the `.dmg` file and drag Winc into the Applications folder. You can also install with Homebrew:

  ```sh
  brew install --cask winc
  ```

- **Windows.** Run the NSIS or MSI installer. The portable ZIP runs `winc.exe` directly after extraction, and keeps its settings and state in a `data` folder next to `winc.exe`. You can also use a package manager:

  ```powershell
  winget install DEEIX-AI.Winc
  scoop bucket add extras; scoop install extras/winc
  ```

- **Linux.** Install the deb or rpm package with your system package manager. Before running an AppImage, allow it to be executed in the file properties. On Arch Linux (x86_64), use the official repository:

  ```bash
  sudo pacman -S winc
  ```

  The signed Winc repository also provides packages for Arch Linux ARM (aarch64):

  ```bash
  curl --proto '=https' --tlsv1.2 -fLO https://winc.si/releases/arch/install-arch.sh && sudo bash install-arch.sh
  ```

Versions installed through Homebrew, winget, Scoop or a package repository are updated by their package manager: `scoop update winc` for Scoop, and `sudo pacman -Syu` for Arch. Versions downloaded directly can be updated inside Winc.

<a id="s-2-2"></a>

### 2.2 First Launch

On first launch, the start page helps you choose the appearance, theme, interface language, keymap and modules. You can change all of these later under Settings. The start page can also import shortcuts from other editors installed on this computer.

The start page provides the following:

- **Open File or Folder.** Open a single file, or open a folder as the workspace.
- **Recent projects.** Lists recently opened folders and files. Click one to open it again.
- **New File.** Creates an untitled file in the editor.

<a id="s-2-3"></a>

### 2.3 Check for Updates

Under Settings → About, you can see the current version, check for updates and read the release notes. When an update is available, an update button appears on the right side of the status bar. The button may read "Restart" or "Retry", depending on the state of the update. If Winc was installed from the Arch repository or with Scoop, the button tells you to run `sudo pacman -Syu` or `scoop update winc`.

<a id="ch-3"></a>

## 3. The Interface

![The Winc main window, showing the file tree, tabs, editor and status bar](/manual/images/en/workspace.png)

The Winc window contains the following areas:

1. **Sidebar.** On the left, with the file tree, outline and search. The buttons at the top of the sidebar switch between views. To show or hide the sidebar, press `⇧⌘F12` (`Ctrl+Shift+F12` on Windows and Linux).
2. **Tab bar.** Above the editor. Each tab shows an open file, a diff, a log, a preview or a terminal. The × on a tab closes it.
3. **Editor.** Shows the current content. The editor can be split into several panes, and each pane has its own tabs.
4. **Panel.** Below or beside the editor, for the terminal, the Git log and other supporting content. You can move the panel, move it to the other side, or collapse it.
5. **Status bar.** At the bottom of the window. It shows the caret position, the encoding, the line ending, the indentation and the language. Click an item in the status bar to open the related setting or menu.

<a id="s-3-1"></a>

### 3.1 Status Bar

The status bar shows different information depending on the content:

- **Caret position.** Shows the line and column. When text is selected, it shows the number of selected characters, and the number of lines when the selection spans several lines. With more than one selection, it shows the number of selections.
- **Word count.** For text and Markdown, shows the number of words, or the number of selected words when text is selected.
- **Read only.** Shown when the file is read-only, or when its folder cannot be written.
- **Large file.** Shown for files above a certain size. Some features, such as syntax highlighting and the minimap, are reduced automatically.
- **Indentation.** Shows "Spaces: N" or the tab setting. Click it to change the indentation style.
- **Language.** Click it to change the language mode of the current file.
- **Git branch.** Shows the current branch. While a Git operation runs, the status bar shows a message such as "Pulling…", and returns to the branch name when the operation finishes.
- **Vim mode.** Shows the current mode, such as "Insert" or "Visual", when Vim mode is on.
- **Language server and formatting.** Shows the state of the language server while it starts or searches for its program, and "Formatting…" or "Fixing…" while formatting or fixing runs.
- **Remote.** When connected to an SSH host, shows the host name. Shows "Disconnected" or "Unresponsive" when the connection is lost or the host does not respond.

![After selecting text, the status bar shows the number of selected characters and lines](/manual/images/en/selection-status.png)

![A tooltip that appears when the pointer rests on a status bar item](/manual/images/en/status-hover.png)

To show or hide the status bar, use the command Show or Hide Status Bar.

<a id="s-3-2"></a>

### 3.2 Command Palette

Press `⇧⌘A` (`Ctrl+Shift+A` on Windows and Linux) to open the command palette, which lists every command in Winc. Type part of a command name to filter the list, and press `Enter` to run the selected command. Each command shows its shortcut on the right. A command without a shortcut can be given one under Settings → Shortcuts.

![The command palette, listing commands and their shortcuts](/manual/images/en/commands.png)

<a id="ch-4"></a>

## 4. Opening Files and Finding Content

<a id="s-4-1"></a>

### 4.1 Open Files and Folders

- **Open a file.** Choose Open…, then select the file. It opens in a new tab.
- **Open a folder.** Choose Open Folder…, then select a folder. The folder becomes the workspace, and the file tree shows its contents.
- **Add a folder.** Choose Add Folder to Project… to add another folder to the workspace. A workspace can contain several folders.
- **Open recent items.** Choose Open Recent… or Open Recent File…. `⌘E` (`Ctrl+E` on Windows and Linux) opens a file that you used recently in this window.
- **Open a folder in a new window.** Choose New Window, then select a folder in the new window.
- **Drag and drop.** Drag a file into the window to open it. When you drag a folder into the window, the setting under Settings → Files, "Drop Folder", decides whether it is added to the project.

**A project** is the set of folders open in a window. The first folder is the one you opened. Folders you add come after it, and all of them appear in the file tree. Search covers all of them. Run configurations and project settings come from the first folder only.

- **Save Project As….** Saves the current folders to a `.winc-project` file. The file lists the folders and can be committed to version control. Open Project… opens it again and replaces the current project. Winc can also open VS Code `.code-workspace` files and Sublime Text `.sublime-project` files, which are read only.
- **Remove from Project.** Removes a folder from the project list. Files on disk are not changed.

<a id="s-4-2"></a>

### 4.2 Go to a File

Press `⇧⌘O` (`Ctrl+Shift+N` on Windows and Linux with the IntelliJ IDEA keymap) to open Go to File…. Type part of the file name, select the file with the arrow keys, and press `Enter`. Matching is fuzzy: the characters you type do not have to be adjacent.

![Go to File, listing the files that match the typed name](/manual/images/en/quick-open.png)

<a id="s-4-3"></a>

### 4.3 Switch Between Files

- Click a tab to switch to it.
- Press `Ctrl+Tab` to switch tabs in most-recently-used order. The tabs are listed while the keys are held, and releasing the keys switches to the selected tab. `Ctrl+Shift+Tab` switches in the reverse order.
- Choose Next Tab or Previous Tab to move through the tabs in order.
- Press `⌥⌘←` or `⌥⌘→` to move back or forward in the navigation history (`Ctrl+Alt+←` and `Ctrl+Alt+→` on Windows and Linux). The mouse back and forward buttons work too.

<a id="s-4-4"></a>

### 4.4 Go to a Line, Symbol or Definition

- **Go to Line.** Press `⌘L` (`Ctrl+G` on Windows and Linux), type a line number, and press `Enter`.
- **Go to Symbol in File.** Press `⌘F12` (`Ctrl+F12` on Windows and Linux) to find a function, type or heading in the current file by name.
- **Show Outline.** Press `⌘7` (`Alt+7` on Windows and Linux) to show the outline of the current file in the sidebar. Markdown headings appear in the outline too.
- **Go to Definition.** Press `⌘B` (`Ctrl+B` on Windows and Linux) to jump to the definition of the symbol under the caret.
- **Find References.** Press `⌥F7` (`Alt+F7` on both) to list every reference to the symbol under the caret.
- **Go to Declaration and Go to Type Definition.** When the language server supports them, run Go to Declaration and Go to Type Definition from the editor context menu or the command palette. In the IntelliJ IDEA preset, Go to Type Definition is `⇧⌘B` (`Ctrl+Shift+B` on Windows and Linux).
- **Go to Supertypes.** When the language server supports it, run Go to Supertypes from the editor context menu or the command palette. In the IntelliJ IDEA preset it is `⌘U` (`Ctrl+U` on Windows and Linux).
- **Switch Header/Source.** In a C, C++ or Objective-C file, press `⌥O` (`Alt+O` on Windows and Linux) to switch between the header and the source file. clangd answers when it is connected; otherwise Winc looks in the same folder and in corresponding `include`/`src` folders, and shows a notice when no matching file exists.
- **Go to Bracket.** Jump between a pair of brackets with `⌃M` (`Ctrl+Shift+M` on Windows and Linux).

![Go to Line](/manual/images/en/goto-line.png)

![Go to Symbol in File, locating a symbol by name](/manual/images/en/goto-symbol.png)

![The outline of the current file](/manual/images/en/outline.png)

<a id="s-4-5"></a>

### 4.5 Manage Tabs

- Click the × on a tab to close it, or press `⌘W` (`Ctrl+F4` on Windows and Linux) to close the current tab.
- Close Other Tabs and Close All Tabs close several tabs at once.
- Reopen Closed Tab restores the tab you closed last.
- The tab context menu includes Copy Path, Copy Relative Path and Reveal in Finder.
- The settings "Close Tab on Double-Click" and "New File on Double-Click" let you close a tab or create a file by double-clicking. "Full Tab Names" shows the complete file name on each tab.
- Unsaved changes are marked on the tab. This marker can be turned off under Settings → Files.

<a id="s-4-6"></a>

### 4.6 Split Panes

The editor can be split into panes, which is useful for comparing two files.

- Split Right and Split Down create a new pane in the editor. The VS Code keymap uses `⌘\` for Split Right. The IntelliJ IDEA keymap has no default shortcut for it; you can add one under Settings → Shortcuts.
- Move to Right Pane and Move to Down Pane move the current tab into a new pane.
- Move to New Window moves the tab into a new window.
- Next Pane and Previous Pane move the focus between panes.
- Toggle Expanded Pane makes the current pane fill the editor. Run it again to restore the layout.
- Unsplit merges all panes into one.

![Split panes, with a Rust source file on the left and a Markdown file on the right](/manual/images/en/split-panes.png)

<a id="ch-5"></a>

## 5. Finding and Replacing

<a id="s-5-1"></a>

### 5.1 Find in the Current File

Press `⌘F` (`Ctrl+F` on Windows and Linux) to open the find bar, then type the text to find. The find bar shows the number of matches and the current position; "3 / 12" means the third of twelve matches. When nothing matches, it shows "No results."

![The find bar, showing the match count and navigation buttons](/manual/images/en/find-bar.png)

- Press `Enter` to go to the next match, and `⇧Enter` (`Shift+Enter` on Windows and Linux) to go to the previous one. `⌘G` and `⇧⌘G` (`F3` and `Shift+F3` on Windows and Linux) do the same.
- The find bar has three toggles: Match Case (`⌥⌘C`, `Alt+C` on Windows and Linux), Whole Word (`⌥⌘W`, `Alt+W`) and Regular Expression (`⌥⌘R`, `Alt+R`).
- Filter Lines hides the lines that do not match. Run it again to show all lines.
- Press `⌥Enter` (`Alt+Enter` on both) to select all matches. Each match gets a cursor, so you can type to change them all at once.
- Press `⇧⌘F7` (`Ctrl+Shift+F7` on Windows and Linux) to highlight the other occurrences of the word under the caret. Clear Word Highlights removes the highlights.
- Press `Esc` to close the find bar.

<a id="s-5-2"></a>

### 5.2 Find in Files

Press `⇧⌘F` (`Ctrl+Shift+F` on Windows and Linux) to open Find in Files. The search covers all files in the workspace and respects `.gitignore`.

Results are grouped by file. Each line shows the file name, the line number and the matching text. Click a result, or select it and press `Enter`, to open the file in the editor with the match selected. The search has the same three toggles as the find bar: Match Case, Whole Word and Regular Expression.

**Filter Files.** Click Filter Files to show two fields. **Include** searches only the files that match its patterns, for example `src, *.rs`. **Exclude** skips the files that match, for example `*.min.js, docs`. Separate several patterns with commas. Patterns use glob syntax, and an empty field means no limit. Turn on Search Ignored Files to include files that `.gitignore` excludes.

Find in Folder… searches only one folder. It is available in the file tree's context menu.

![Find in Files, with results grouped by file](/manual/images/en/find-in-files.png)

<a id="s-5-3"></a>

### 5.3 Replace in Files

Press `⇧⌘R` (`Ctrl+Shift+R` on Windows and Linux) to open Replace in Files. Before you replace:

- **Files that are not open are changed directly, and this cannot be undone.** Check every search result before you choose Replace All.
- Open files are changed in the editor and must be saved.
- Before Replace All runs, Winc asks you to confirm. The dialog shows the number of files, the number of matches and the replacement text. The change is made only after you confirm.
- If a file changed after the search, that match is skipped, and the result explains why.
- When there are too many results, Replace All asks you to narrow the search first.

Replace This Match replaces a single result, and asks for confirmation only for that result.

![Replace in Files, showing the search and replacement text and the results](/manual/images/en/replace-in-files.png)

<a id="ch-6"></a>

## 6. Editing and Saving

<a id="s-6-1"></a>

### 6.1 Basic Editing

- Type directly to change text. Your system input method works as usual.
- `⌘Z` undoes and `⇧⌘Z` redoes (`Ctrl+Z` and `Ctrl+Shift+Z` on Windows and Linux).
- Delete Line uses `⌘⌫` (`Ctrl+Y` on Windows and Linux). Copy Line Down uses `⌘D` (`Ctrl+D` on Windows and Linux) and inserts the copy below the current line.
- Move Line Up and Move Line Down use `⇧⌥↑` and `⇧⌥↓` (`Shift+Alt+↑` and `Shift+Alt+↓` on Windows and Linux).
- Toggle Line Comment uses `⌘/` (`Ctrl+/` on Windows and Linux).
- Insert Line Above and Insert Line Below use `⌥⌘Enter` and `⇧Enter` (`Ctrl+Alt+Enter` and `Shift+Enter` on Windows and Linux).
- Join Lines uses `⌃⇧J` (`Ctrl+Shift+J` on Windows and Linux).
- Indent Lines and Outdent Lines change the indentation of the selected lines.
- Sort Lines Ascending and Sort Lines Descending sort the selected lines alphabetically. Trim Trailing Whitespace removes spaces at the end of each line.
- Transform to Uppercase, Transform to Lowercase and Transform to Title Case change the case of the selected text.
- Pretty Print JSON and Minify JSON format or compress JSON. Unescape Unicode and Escape Unicode convert between a character and its Unicode escape.

<a id="s-6-2"></a>

### 6.2 Cursors and Selections

- Expand Selection uses `⌥↑` and Shrink Selection uses `⌥↓` (`Ctrl+W` and `Ctrl+Shift+W` on Windows and Linux).
- Press `⌃G` (`Alt+J` on Windows and Linux) to add the next occurrence of the selected text to the selection, which creates another cursor.
- Press `⌃⌘G` (`Ctrl+Shift+Alt+J` on Windows and Linux) to select every occurrence of the text in the file.
- Press `⇧⌥G` to add a cursor at the end of each selected line.
- Press `Esc` to keep only the primary cursor. Undo Cursor Action and Redo Cursor Action restore or repeat changes to the cursors.
- Column selection selects the same column across several lines. The commands are Column Select Up, Column Select Down, Column Select Left and Column Select Right.
- On macOS, the IntelliJ IDEA keymap keeps the Emacs-style caret keys of text fields: `⌃A` moves to the start of the line, `⌃E` to the end, `⌃B`, `⌃F`, `⌃P` and `⌃N` move left, right, up and down, `⌃K` cuts to the end of the line, and `⌃L` scrolls the caret line to the middle.

<a id="s-6-3"></a>

### 6.3 Bookmarks and Folding

- Press `F3` (`F11` on Windows and Linux) to toggle a bookmark. Press `⌘F3` (`Shift+F11` on Windows and Linux) to list all bookmarks. Next Bookmark and Previous Bookmark move between them, and Clear All Bookmarks removes them.
- Press `⌘-` to fold the current region, and `⌘=` to unfold it (`Ctrl+-` and `Ctrl+=` on Windows and Linux).
- `⌥⌘-` folds recursively, and `⌥⌘=` unfolds recursively.
- `⇧⌘-` folds all regions, and `⇧⌘=` unfolds all regions.
- Press `⌥⌘*` followed by a digit from `1` to `5` to fold to that level (`Ctrl+Shift+*` on Windows and Linux).

<a id="s-6-4"></a>

### 6.4 Saving

- Press `⌘S` (`Ctrl+S` on Windows and Linux) to save the current file.
- Saving can format the file and fix problems automatically. These options are under Settings → Formatting; see [Chapter 12](#ch-12).
- Save Without Formatting applies to one save only. It skips formatting, fixing and tidying, and does not change any setting. The command has no default shortcut; you can add one under Settings → Shortcuts.
- Save All saves every modified file. It has no default shortcut.
- Trim Trailing Whitespace and Insert Final Newline are save options. They remove spaces at the end of lines and add a line break at the end of the file. Settings in `.editorconfig` take precedence over them.
- Reload from Disk discards the unsaved changes in the current file and reads the content from disk again.

<a id="s-6-5"></a>

### 6.5 Auto Save, Hot Exit and Restore

- **Auto Save.** Under Settings → General, set it to save when you switch tabs, terminals or applications, or to save one second after you stop typing.
- **Hot Exit.** When it is on, Winc does not ask whether to save when you quit. The next launch restores the unsaved changes.
- **Confirm Before Closing.** Asks for confirmation before you close a window or quit Winc.
- **Restore Previous Window.** Reopens the folder or files and tabs from the last session when Winc starts.
- **Remember Window Position.** Uses the position of the window when it was last closed.

<a id="s-6-6"></a>

### 6.6 Encoding, Line Endings and Indentation

The status bar shows the caret position, the line ending (LF or CRLF), the encoding, the indentation and the language of the current file.

- Change End of Line Sequence switches the line ending of the file.
- Detect Indentation from Content determines the indentation from the file content.
- Use Spaces for Indentation and Use Tabs for Indentation set the indentation style of the file. Convert Indentation to Spaces and Convert Indentation to Tabs rewrite the existing indentation.
- Change Language Mode… changes the language of the current file. The language decides the highlighting, the formatter and the language server.

<a id="s-6-7"></a>

### 6.7 Files Changed Outside Winc

What happens when another program changes a file depends on whether you have unsaved changes in Winc.

- **No unsaved changes.** Winc reads the new content from disk by itself and shows "Reloaded file name". The undo history is cleared after the reload.
- **Unsaved changes.** Winc does not read the new content. A conflict notice appears in the upper-right corner of the window, and you must choose how to resolve it before you save:
  - **Take Disk Version.** Discards the unsaved changes in Winc and uses the content on disk. Undo restores the unsaved changes.
  - **Keep My Changes.** Keeps the content in Winc. The next save overwrites the version on disk.
  - **Compare.** Shows the disk version and your version side by side, so you can choose which one to keep.

Compare the two versions before you overwrite the file, so that no changes are lost.

<a id="s-6-8"></a>

### 6.8 Vim Mode

Turn on Vim Mode under Settings → Editor, or run Toggle Vim Mode. Vim modes and keys are then available in the editor, in Markdown previews, in the file tree and in the Git log. The clipboard setting decides how Vim registers relate to the system clipboard: only the `"+` and `"*` registers, synchronized when yanking, or always synchronized. "Use Find Bar" makes `/` open the find bar. "Highlight on Yank" briefly highlights text when it is copied.

With "Use Find Bar" off, `/` and `?` open Vim's search line, which accepts patterns and offsets.

![The editor in Vim mode, with the current mode shown in the status bar](/manual/images/en/vim-mode.png)

<a id="s-6-9"></a>

### 6.9 Moving Through Diffs

In a diff, `F7` and `⇧F7` go to the next and previous change (`F7` and `Shift+F7` on Windows and Linux). `⌃⇧→` and `⌃⇧←` go to the next and previous file (`Shift+Alt+→` and `Shift+Alt+←` on Windows and Linux).

In a diff, Copy to Left and Copy to Right copy a change to the other side. Compare with Clipboard and Compare with Saved compare the current file with the clipboard or with the saved version.

You can also compare two files directly:

- **Open files.** Right-click a tab and choose Compare with Current Tab; the current tab is on the left. When several tabs are open, the menu also has Compare with Other Tab, which lists the other tabs that can be compared.
- **Files on disk.** Select two files in the file tree, right-click, and choose Compare Selected Files. The item is not shown when the number of selected files is not two.

<a id="ch-7"></a>

## 7. Markdown and Previews

<a id="s-7-1"></a>

### 7.1 Three Display Modes

When you open a Markdown file, use these commands to change the display mode:

- **Show Source Only.** Shows the source only. Shortcut: `⌥⌘1` (`Shift+Alt+1` on Windows and Linux).
- **Show Source and Preview.** Shows the source on the left and the preview on the right. Shortcut: `⌥⌘2` (`Shift+Alt+2`). The split position can be set to left, right, top or bottom under Settings → Markdown.
- **Show Preview Only.** Shows the rendered result only. Shortcut: `⌥⌘3` (`Shift+Alt+3`).

![Markdown split view, with the source on the left and the preview on the right](/manual/images/en/md-split.png)

In the preview, hold `⌘` (`Ctrl` on Windows and Linux) and click a link to open it in your browser. Code blocks in the preview can be copied, and diagrams can be expanded or collapsed.

![Markdown preview](/manual/images/en/md-preview.png)

<a id="s-7-2"></a>

### 7.2 Writing Shortcuts

The table lists the writing shortcuts for Markdown files. The Windows and Linux keys are in the right-hand column.

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Toggle Bold | `⌘B` | `Ctrl+B` |
| Toggle Italic | `⌘I` | `Ctrl+I` |
| Toggle Inline Code | `⇧⌘C` | `Ctrl+Shift+C` |
| Toggle Strikethrough | `⇧⌘S` | `Ctrl+Shift+S` |
| Insert Link | `⌘K` | `Ctrl+K` |
| Heading 1 to 6 | `⌘1` to `⌘6` | `Ctrl+1` to `Ctrl+6` |
| Paragraph | `⌘0` | `Ctrl+0` |
| Insert Table | `⌥⌘T` | `Ctrl+T` |
| Code Block | `⌥⌘C` | `Ctrl+Shift+K` |
| Math Block | `⌥⌘B` | `Ctrl+Shift+M` |
| Toggle Quote | `⌥⌘Q` | `Ctrl+Shift+Q` |
| Toggle Ordered List | `⌥⌘O` | `Ctrl+Shift+[` |
| Toggle Bullet List | `⌥⌘U` | `Ctrl+Shift+]` |
| Toggle Task Checkbox | `⌥⌘X` | `Alt+X` |
| Insert Image | `⌃⌘I` | `Ctrl+Shift+I` |
| Paste as Plain Text | `⌥⇧⌘V` | `Ctrl+Alt+Shift+V` |
| Toggle Focus Mode | `F8` | `F8` |
| Toggle Typewriter Mode | `F9` | `F9` |

When the Writing Shortcuts setting is on, these shortcuts also work in the source.

<a id="s-7-3"></a>

### 7.3 The Writing Menu

Type `/` in a Markdown file to open the writing menu. It offers:

- Headings 1 to 3, bullet and ordered lists, task lists, quotes, collapsible blocks, code blocks, math blocks, tables, dividers, images and links.
- Callouts: Note, Tip, Important, Warning and Caution.
- Inline math, flowcharts, sequence diagrams and Gantt charts.
- A table of contents and today's date.

When you select text, a formatting toolbar appears nearby, with buttons for bold, italic, strikethrough, inline code, highlight and links.

![The writing command menu: a quick grid of headings and common blocks on top, the other commands below](/manual/images/en/slash.png)

<a id="s-7-4"></a>

### 7.4 Tables, Formulas and Diagrams

- **Tables.** Rows and columns can be inserted or deleted in the preview.
- **Formulas.** Inline formulas and math blocks are written in LaTeX syntax and rendered in the preview as you read.
- **Diagrams.** Flowcharts, sequence diagrams and Gantt charts are written in Mermaid syntax and rendered as graphics. When there are many diagrams, you can expand all of them or collapse them.
- **Heading outline.** The list of headings can be pinned, which helps when you navigate a long document.
- **Line numbers and strict line breaks.** Under Settings → Markdown, you can show line numbers for the Markdown source, and turn on Strict Line Breaks so that a single line break starts a new line.

<a id="s-7-5"></a>

### 7.5 Writing Display Settings

Under Settings → Markdown, you can adjust how writing looks:

- **Font and size.** The preview font and size can be set separately.
- **Text width.** Standard, Wide or Full.
- **Drag handles.** When on, you can drag blocks and list items in the preview to reorder them.
- **Focus and typewriter modes.** Toggled with `F8` and `F9`; see [section 7.2](#s-7-2).
- **Remote images.** Decides whether images from the network are loaded in Markdown.
- **Formatting toolbar.** Shows or hides the toolbar that appears when text is selected.

<a id="s-7-6"></a>

### 7.6 Pasting Images

Copy an image from a web page or a screenshot, then paste it into a Markdown file to insert the image. The folder and file name for pasted images are set under Settings → Markdown. By default, images are saved in the folder of the file, and the file name is `image`. Paste as Plain Text (`⌥⇧⌘V`) pastes only the text.

<a id="s-7-7"></a>

### 7.7 Previews of Other Files

- **Images and SVG.** Hold `Ctrl` (`⌘` on macOS) and scroll, or pinch with two fingers, to zoom. The point under the pointer stays in place. Press `Ctrl` or `⌘` with `+`, `-` or `0` to zoom in, out or back to the original size. Double-click to fit the image to the window. On touch screens, pinch with two fingers.
- **PDF.** Zoom works the same way as for images.
- **Animated GIFs.** The play and pause buttons in the bottom right corner of an image tab control GIF playback; until played, the first frame is shown. On Linux, playback pauses when the window is minimized and stays paused after the window is restored, until you press Play.
- **Word documents (docx).** Shows the body text and comments.
- **EPUB e-books (epub).** Like Word documents, shown as a reading view formatted from the converted text. You can jump to chapters from the outline.
- **Spreadsheets (xlsx, csv, tsv).** You can switch between the sheets of a workbook. "Align Columns" aligns the columns of CSV and TSV files.
- **LaTeX.** Requires a LaTeX program. Set its path under Settings → Markdown; if the path is empty, Winc searches for the program.

<a id="ch-8"></a>

## 8. Folders and Files

<a id="s-8-1"></a>

### 8.1 File Tree

The file tree on the left shows the files and folders in the workspace. Click a folder to expand or collapse it, and click a file to open it in the editor.

The buttons at the top of the file tree create a file, create a folder, refresh the tree, collapse all folders and reveal the current file. In the file tree, press `Space` to preview the selected file while the focus stays in the tree. In a workspace with several folders, Collapse All Folders also collapses the top-level folders.

**Filter the tree.** With the file tree focused, press `⌘F` (`Ctrl+F` on Windows and Linux) to open the filter box, or press `f` in Vim Mode, then type a name. The filter matches names in folders that are already expanded. Folders with matches are expanded automatically; when there are too many matches, only the first ones are expanded. Press `Esc` to clear the filter, and press `Esc` again to close it. If the box is empty when focus leaves it, it closes.

<a id="s-8-2"></a>

### 8.2 Context Menu

Right-click a file or folder to use the following commands:

- **New File** and **New Folder**.
- **Open in New Window**, **Open with Default Application**, **Reveal in Finder**, **Open in Terminal**.
- **Find in Folder…** (`⇧⌘F`) searches only the selected folder.
- **Cut**, **Copy** and **Paste**.
- **Copy Path** (`⇧⌘C`), **Copy Relative Path**, **Copy File Name** and **Copy as Prompt**.
- **Rename…** (`⇧F6`) and **Delete**. Delete moves the item to the Trash, so you can restore it from there. **Delete Permanently** (`⌥⌘⌫`) does not use the Trash, and the item cannot be restored.

![The file tree context menu](/manual/images/en/file-tree-menu.png)

<a id="s-8-3"></a>

### 8.3 Display and Sorting

Under Settings → Files, you can change how the file tree is displayed:

- **Sort Order.** Sort by name or by modification time.
- **Compact Folders.** A folder that contains only one subfolder is shown on a single line.
- **Excluded Files.** Files and folders in this list are hidden from the file tree, Quick Open and search. Write entries as you would in .gitignore. To skip files in one search only, use Exclude under Filter Files instead.
- **Auto Reveal Current File.** When you switch tabs, the file tree expands and selects the file of the active tab.
- **Show File Details.** Shows the size and modification time next to each file name.
- **Expand Long Names on Hover.** When a file name is too long for the width, hover over it to see the full name.
- **Outline Position.** Places the outline below the file tree, in the bottom auxiliary bar, or in the right auxiliary bar.

<a id="s-8-4"></a>

### 8.4 System Integration

- **File Associations.** Lists Winc as an option for opening source code and text files.
- **Explorer Context Menu.** On Windows, adds an entry that opens files and folders in Winc to their context menu.

<a id="ch-9"></a>

## 9. Git

Git features must be turned on under Settings → Modules first. Once they are on, Winc looks for the Git repository that contains the current folder. If the folder is not part of a repository, the Git commands report "The current folder is not a Git repository."

If a repository is configured with programs that run automatically during Git operations, such as credential helpers or hooks, Winc asks whether to trust that repository and lists those programs. Trust only repositories from sources you know. Without trust, Winc still shows the status of changes, but operations that run those programs, such as committing or switching branches, are unavailable. To stop the prompt, turn on Trust All Repositories under Settings → Git.

![The Git log, showing the commit graph, the list of commits and the details of the selected commit](/manual/images/en/git-log.png)

<a id="s-9-1"></a>

### 9.1 View the Log and Changes

- **Git: Show Log.** Press `⌘9` (`Alt+9` on Windows and Linux). The log shows the commit graph, the list of commits and the details of the selected commit. You can filter it by branch, author, date or path, and search by message or commit ID. The log opens in the Git panel or in the editor, as set under Settings → Git → Log Placement. If the remote of a commit has a recognizable web address, the right-click menu of the commit also has Open in Browser and Copy Web Link.
- **Git: Show Changes.** Press `⌘0` (`Alt+0` on Windows and Linux) to show the changes to the current file. Word-level changes are highlighted. Under Settings → Git, you can switch to inline display, collapse unchanged content, and turn on Tree View for Changes.
- **Diagnostics in diffs.** An unstaged diff shows language server diagnostics and their hover tips on the working-tree side, in side-by-side, inline and combined views.
- **Git: Show Uncommitted Changes.** Shows all uncommitted changes in one tab.
- **Git: Blame.** Shows the commit that last changed each line. When Current Line Blame is on, the caret line shows the commit message of its last change.
- **Git: Show History of Current File.** Shows how the current file changed in each commit.
- **Git: Show Selection History.** Shows how the selected code changed.
- **Git: Compare with Branch…** compares the current branch with another branch.
- **Git: Show Output** shows the output of Git commands, which helps when you investigate a problem.

![An example of the diff view](/manual/images/en/git-diff.png)

![Blame: the author and date of each line on the left, and the commit message on hover](/manual/images/en/blame.png)

<a id="s-9-2"></a>

### 9.2 Stage, Revert and Commit

- **Stage.** Select files or lines in the changes view, then run Git: Stage Current File. Git: Stage All Changes and Git: Unstage All Changes handle every file at once. Staging Area Layout can be set to list or tree.
- **Revert.** Git: Revert Change at Caret (`⌥⌘Z`, `Ctrl+Alt+Z` on Windows and Linux) undoes the change block under the caret. Git: Revert Selected Files in the changes view undoes all changes to the selected files. Reverting discards uncommitted edits, so check before you run it.
- **Commit.** Press `⌘K` (`Ctrl+K` on Windows and Linux) and run Git: Commit…. Type the commit message in the commit view. Use a short first line for the summary, followed by a longer description.
- **Edit the commit message.** Git: Edit Commit Message… changes the message of the selected commit.
- **Undo a commit.** You can undo the latest commit after confirming. The changes stay in the staging area.
- **Go to a commit.** Git: Go to Revision… (commit, branch or tag) jumps to a specific revision. Git: Go to Parent Commit and Git: Go to Child Commit move through the history.

If conflicts remain unresolved, Winc asks you to resolve them before you commit.

![The commit view, listing the files to commit and the commit message field](/manual/images/en/commit.png)

<a id="s-9-3"></a>

### 9.3 Pull, Push and Sync

- **Pull.** Run Git: Pull (`⌘T`, `Ctrl+T` on Windows and Linux). Git: Pull with Rebase rebases instead of merging, and Git: Pull from… chooses the source. The pull method (merge or rebase) is set under Settings → Git and follows the Git configuration by default.
- **Push.** Run Git: Push (`⇧⌘K`, `Ctrl+Shift+K` on Windows and Linux). Git: Push to… chooses the target remote and branch. When Confirm Before Pushing is on under Settings → Git, Winc asks you to confirm before it pushes.
- **Sync.** Git: Sync pulls and then pushes.
- **Fetch.** Git: Fetch downloads the latest commits from the remote without changing the current branch. Auto Fetch can fetch on a schedule.

<a id="s-9-4"></a>

### 9.4 Branches, Stashes and Worktrees

- **Switch branch.** Git: Switch Branch… selects a local or remote branch.
- **New branch.** Git: New Branch… creates a branch. Git: Rename Branch… renames the current one.
- **Stash.** Git: Stash Changes… stores the uncommitted changes in a stash, so you can restore them later.
- **Worktrees.** Git: New Worktree… creates another working directory for the same repository. Git: Switch Worktree… moves between worktrees. Under Settings → Git, you can choose whether a worktree opens in a new window or the current window.
- **Repositories.** Git: Switch Repository switches between the repositories you have added. Git: Add Repository… adds one, Git: Clone Repository… clones one from a remote, and Git: Initialize Repository creates a new one.

Right-click a branch in the branch list of the Git panel to get these commands:

| Command | What it does |
| --- | --- |
| Check Out | Switches to the branch |
| Check Out in New Worktree | Opens the branch in a new worktree |
| New Branch from This Branch… | Starts a new branch from it |
| Merge into Current Branch | Merges it into the current branch |
| Rebase Current Branch onto This Branch | Rebases |
| Compare with Current Branch | Shows the changes of the two branches since they diverged; Swap Sides shows the changes of the other side |
| Delete Branch | Deletes the branch. When you delete a local branch that has an upstream, you can also delete the remote branch |

<a id="s-9-5"></a>

### 9.5 Conflicts

When a merge or pull produces conflicts, the number of conflicts is shown in the Git interface. Each conflict in a file shows both versions and offers these choices:

- **Accept Current.** Keeps the content of the current branch.
- **Accept Incoming.** Keeps the content of the branch being merged.
- **Keep Both.** Keeps both versions.
- **Edit Manually.** Edits the conflicting region directly.

The bar at the top right shows the number of conflicts, lets you move between them, and offers Three-Way, Accept All Current and Accept All Incoming. The header of each conflict also has Compare, which shows the two versions side by side.

![Resolving a conflict: the actions are listed above each conflict, and the bar at the top right shows the conflict count](/manual/images/en/conflict.png)

When a merge or rebase stops at conflicts, the operation banner shows "Conflicts." After you resolve all of them, you can continue the operation.

<a id="s-9-6"></a>

### 9.6 The Git Panel and Settings

- **Git panel.** The panel shows the commit graph, the list of commits and the changes. Show Git Panel and Hide Git Panel toggle it. Move Log to Editor and Move Log to Panel change where the log opens.
- **Credentials.** Remember Credentials lets Winc keep the sign-in password for a remote.
- **Trust.** Trust All Repositories is a Git setting in the same group.
- **Line counts.** Line Counts shows the lines added and removed by each commit in the commit list.
- **Repository scan depth.** Scan Depth for Repositories sets how many levels below an opened folder Winc searches for repositories.

<a id="s-9-7"></a>

### 9.7 Generate a Commit Message

After you enter the service URL, API key, API protocol and model under Settings → AI, you can run Git: Generate Commit Message. Winc writes a message from the staged changes and fills it into the commit view, where you can edit it before committing. The prompt can be customized on the same page; a custom prompt replaces the built-in one entirely.

When it generates, Winc sends the diff of the changes to be committed, the current branch name and the titles of recent commits to the configured model service.

When the service URL is empty, Winc uses the official address of the selected protocol and appends the request path to it. Enter a service URL up to its version path, for example `https://api.openai.com/v1`:

| API protocol | Service URL when empty | Request path | Authentication header |
| --- | --- | --- | --- |
| Chat Completions | `https://api.openai.com/v1` | `/chat/completions` | `Authorization: Bearer` |
| Responses | `https://api.openai.com/v1` | `/responses` | `Authorization: Bearer` |
| Messages | `https://api.anthropic.com/v1` | `/messages` | `x-api-key` |
| Interactions | `https://generativelanguage.googleapis.com/v1beta` | `/interactions` | `x-goog-api-key` |

The Messages protocol also sends an `anthropic-version` header. If the service needs other headers, add them under Headers.

![The AI settings page, where you set the service URL, key and model](/manual/images/en/settings-ai.png)

<a id="ch-10"></a>

## 10. Terminal

The terminal must be turned on under Settings → Modules first.

<a id="s-10-1"></a>

### 10.1 Open and Switch

- **Focus or Hide Terminal.** Press `⌥F12` (`Alt+F12` on Windows and Linux).
- **Show or Hide Panel.** Terminal: Show or Hide Panel toggles the terminal panel. Terminal: Expand or Collapse Other Panel toggles the panel on the other side.
- **New terminal.** In the terminal, press `⌘T` (`Ctrl+Shift+T` on Windows and Linux). New Terminal creates one in the panel, and Terminal: New in Editor Area creates one in the editor.
- **Starting folder.** New terminals start in the workspace folder of the active editor file; when the active file is untitled or outside the workspace, they start in the primary workspace folder.
- **Close a terminal tab.** In the terminal, press `⌘W` (`Ctrl+Shift+W` on Windows and Linux).
- **Switch terminals.** Press `⇧⌘]` and `⇧⌘[` to go to the next or previous terminal (`Ctrl+Shift+]` and `Ctrl+Shift+[` on Windows and Linux). Press `Ctrl+1` to `Ctrl+9` to focus the terminal with that number (`Ctrl+Shift+1` to `Ctrl+Shift+9` on Windows and Linux).
- **Maximize the panel.** Terminal: Maximize Panel (`⇧⌘'`, `Ctrl+Shift+'` on Windows and Linux) makes the terminal fill the window.
- **Change the position.** Terminal: Toggle Panel Position switches between the bottom and the side. Terminal: Move to Editor Area and Terminal: Move to Other Panel move a terminal tab. Terminal: Move to New Split opens the terminal in a new split.

![The terminal panel below the editor](/manual/images/en/terminal.png)

<a id="s-10-2"></a>

### 10.2 Work in the Terminal

- **Find.** In the terminal, press `⌘F` (`Ctrl+Shift+F` on Windows and Linux) to search the output.
- **Find in Files.** While the terminal has focus, Find in Files, Replace in Files and Find in Files (Dialog) still run; find and replace inside the document stay with the terminal.
- **Copy and paste.** In the terminal, use `⌘C` and `⌘V` (`Ctrl+Shift+C` and `Ctrl+Shift+V` on Windows and Linux).
- **Clear.** Press `⌘K` (`Ctrl+Shift+K` on Windows and Linux) to clear the terminal.
- **Scroll.** Terminal: Scroll to Top and Terminal: Scroll to Bottom use `⌘Home` and `⌘End` (`Ctrl+Shift+Home` and `Ctrl+Shift+End` on Windows and Linux).
- **Move between commands.** `⌘↑` and `⌘↓` move between commands in the terminal (`Ctrl+↑` and `Ctrl+↓` on Windows and Linux).
- **Fold output.** `⌥⌘[` folds the output of a command and `⌥⌘]` unfolds it. Windows and Linux have no default keys for these commands; you can add them under Settings → Shortcuts.
- **Rename.** Terminal: Rename gives a terminal tab a name that is easy to recognize.
- **Errors.** `F2` and `⇧F2` go to the next and previous error (`F2` and `Shift+F2` on both).

Copy on Select, and the right-click behavior (show a menu, or copy and paste directly), are set under Settings → Terminal.

<a id="s-10-3"></a>

### 10.3 Run Configurations

Common run commands are saved in `.winc/run.json` in each workspace folder (the opened folder and added folders) and can be shared with the repository. A remote folder's file is read on the remote host and its commands run there. Run Current Configuration runs the selected configuration in the terminal; its default shortcut is `⌃R` (`Shift+F10` on Windows and Linux). Stop Current Configuration is `⌘F2` (`Ctrl+F2` on Windows and Linux).

Edit Run Configurations opens the file. If the file does not exist, Winc creates one for the project type.

The file holds a `configurations` array. Each item is one configuration:

```json
{
  "configurations": [
    {
      "name": "dev",
      "command": "npm",
      "args": ["run", "dev"],
      "cwd": ".",
      "env": { "NODE_ENV": "development" }
    }
  ]
}
```

| Field | Required | Description |
| --- | --- | --- |
| `name` | Yes | The name of the configuration. Names must be unique in the file; a later duplicate is ignored. |
| `command` | Yes | The command, run by the shell. |
| `args` | No | Arguments appended after the command. Each item is one string and is passed to the program as written. |
| `cwd` | No | The working directory. A relative path is relative to the opened folder. Defaults to the opened folder. |
| `env` | No | Extra environment variables. Keys and values are strings. |

Each folder reads its own configuration. Without a `run.json`, Winc offers common commands detected from that folder's project files, such as the scripts in `package.json`, `Cargo.toml`, `go.mod` or `pyproject.toml`. Nothing is written to the project. An invalid item is skipped and its reason is shown; the other configurations still work.

Winc asks for confirmation before it runs a configuration from the project, and asks again if its command, arguments, directory or environment variables change. See [Section 10.7](#s-10-7).

When several folders have configurations, the opened folder's configurations come first and added folders follow; in the menu, a configuration name is prefixed with its folder name.

When you switch to a terminal tab started by a run configuration, the menu and the Run and Stop buttons select that tab's configuration automatically; ordinary shell tabs, install or plugin task tabs, and configurations that were removed or renamed keep the current selection. Run configuration tabs are not restored when a window is reopened, and the tab stays after the program exits so you can read its output.

See [Appendix E](#ch-appendix-e) for every field of `.winc/run.json`, validation and detected commands.

Run Current File runs the current Python or shell script directly.

<a id="s-10-4"></a>

### 10.4 Shell, Interpreter and Appearance

- **Default shell.** Choose the shell for new terminals under Settings → Terminal.
- **Python virtual environments.** The Python virtual environment of the project is loaded automatically. Select Python Interpreter to choose a different interpreter.
- **Shell integration.** When it is on, Winc recognizes where each command starts and ends, which enables moving between commands, folding output and error navigation.
- **Terminal application priority.** Decides whether a full-screen program receives keystrokes before Winc's shortcuts.
- **Meta key.** Decides whether the Option key on macOS acts as the Meta key in the terminal.
- **Font and size.** The terminal font, size, weight and cursor blinking are set under Settings → Terminal.
- **Restore last output.** Restores the output of the last terminal session when Winc starts.
- **Confirm before closing.** Asks for confirmation before you close a terminal that is still running.

<a id="s-10-5"></a>

### 10.5 Run Selected Code

- **Terminal: Run Selected Code.** Select some text and run this command to send the selection to the terminal.
- **Statement mode.** With no selection, the same command sends the statement at the caret and moves the caret to the next statement. An indented Python block is sent as a whole.
- **Interactive interpreter.** Python code sent to an interactive interpreter ends its input without an extra Enter.

<a id="s-10-6"></a>

### 10.6 Program Status Indicators

A program that supports the OSC 7501 protocol (revision 0.4), such as an AI coding assistant, can report its state to the terminal. The state appears as a dot on the terminal tab:

- **Needs approval**, **Needs an answer**, **Needs sign-in** and **Needs attention**: the program is waiting for you.
- **Error**: the program reported an error.
- **Finished** and **Running**: the program has ended, or is still working.

Hover over the dot to see the message and progress the program reported. When a background tab needs attention, Winc shows a notice. When a command ends, the terminal shows "Finished" or "Failed with exit code N", and you can jump to the position of a failed command.

<a id="s-10-7"></a>

### 10.7 Confirmations and Trust

To protect your system and projects, Winc asks for confirmation in these cases:

- **Running project configurations.** A command from the project's `.winc/run.json`, or a command that Winc generates from project files, is shown with its command, working directory and environment variables. Run it only if you trust the project.
- **Loading the Python environment of a project.** Programs in the project's virtual environment run before system commands of the same name. Winc asks before loading it. Load it only if you trust the project.
- **Pasting several lines.** When a program in the terminal has not turned on bracketed paste, each line of pasted text runs as a separate command. Before pasting, Winc shows the number of lines and asks for confirmation.
- **Ending running programs.** Closing a terminal tab, closing a window, quitting Winc or opening another folder asks for confirmation when programs are still running in the terminal.

The Python interpreter selection also has an Automatic option. It uses the interpreter of the project's virtual environment, uv or Poetry, and falls back to the system interpreter.

<a id="s-10-8"></a>

### 10.8 Links and Port Forwarding

- **File links.** File paths in terminal output can be clicked to open the file at the reported position.
- **Web links.** Web addresses in terminal output can be clicked to open in your browser.
- **Port forwarding.** In a terminal on an SSH remote, clicking a `localhost` address forwards the remote port to your computer automatically. If no program listens on the remote port, Winc reports that no program is listening.

<a id="s-10-9"></a>

### 10.9 Pasting Images and Uploads

- When you paste an image from the clipboard into a terminal on an SSH remote, Winc uploads the image to the remote host and types its remote path into the terminal. Uploads have a size limit, and larger images are not uploaded.
- If Winc cannot read the clipboard image, or cannot create the folder on the remote host, it explains why.
- In a local terminal, a pasted image is saved on your computer, and Winc shows where it was saved.
- Folders cannot be pasted into a remote terminal.
- Copied files and images pasted into a terminal become paths in the file system the program runs on, on every platform. A program that reads the clipboard itself still receives `Ctrl+V`.

<a id="ch-11"></a>

## 11. Remote Hosts and WSL

SSH remote must be turned on under Settings → Modules first.

<a id="s-11-1"></a>

### 11.1 Open a Folder over SSH

1. Run Remote: Connect to SSH Host…, then enter the host address and user name.
2. Complete the sign-in as prompted. Under Settings → Remote, you can choose whether to remember SSH passwords.
3. After you connect, run Open Folder… and select a folder on the remote host.

Editing, search, formatting, Git and the terminal all run on the remote host. The status bar shows the connection: the host name when the connection is healthy, "Disconnected" when it is lost, and "Unresponsive" when the host does not respond. To end the connection, run Remote: Disconnect.

Under Settings → Remote, Defaults lets you set a default server directory (`remote.serverDir`) and Default Environment Variables (`remote.env`) for all hosts before you first connect; settings for one host under `remote.hosts` take priority. Per-host settings can also set the shell, language server and formatter commands, and forwarded ports. See [Appendix D](#ch-appendix-d).

Remote hosts can run Linux, macOS or Windows. The proxy setting is used when a host can only be reached through a proxy.

![The Remote settings page, where you choose whether to remember SSH passwords](/manual/images/en/settings-remote.png)

<a id="s-11-2"></a>

### 11.2 Open a Folder in WSL

On Windows, run Open WSL Folder and select a folder in a WSL distribution. After it opens, the folder works like a local folder.

<a id="ch-12"></a>

## 12. Formatting and Language Servers

<a id="s-12-1"></a>

### 12.1 Format on Save

Under Settings → Formatting, you can choose what Winc does on save:

- **Format.** Runs the formatter for the language, such as rustfmt, Prettier, Black, Ruff or gofmt, on the whole file.
- **Fix Problems.** Applies the automatic fixes provided by the language tool.
- **Excluded Languages.** Languages in this list are not formatted or fixed on save.

Winc does not bundle formatters or fixers; it uses the tools installed on the system or in the project. You can choose a preset, or run Custom Command… to specify another program. If a formatter cannot be found, Winc shows that the tool was not found, and How to Install… next to it lists the installation instructions. Try again after installing it; you do not need to restart Winc. Format Document (`⌥⌘L`, `Ctrl+Alt+L` on Windows and Linux) formats the whole file on demand. Format Selection has no default shortcut.

To set the tool for one language, use `format.commands` for formatting and `format.fixCommands` for fixing. Each entry maps a language to a command and its arguments, for example `"rust": "rustfmt --edition 2021"`. An empty string lets Winc choose the tool automatically. `false` turns off the tool for that language.

A project can set whether to format and fix on save and which languages to exclude in `format` in `.winc/config.json` (`onSave`, `fixOnSave`, `onSaveExclude`); project settings take priority over user settings. If a project turns on format or fix on save while you have not, the first save asks for confirmation. Project settings cannot set `format.commands` or `format.fixCommands`; those keys belong in the user config. See [Appendix D](#ch-appendix-d).

![The Formatting settings page](/manual/images/en/settings-format.png)

<a id="s-12-2"></a>

### 12.2 Language Servers

Language servers are separate programs that give the editor errors and warnings, completion, Go to Definition, Find References, rename and code actions. Winc does not ship any. Install the ones you need and turn on Language Servers under Settings → Modules. This feature is experimental.

**Enable for a project**

When you open a project and Winc finds a usable server, it asks whether to enable language servers for that project. A language server may run code from the project, so choose Enable only for projects you trust.

- Stop being asked: click the server in the status bar and choose Don't Ask for This Project.
- Turn it off for an enabled project: choose Disable Language Server for This Project in the same menu.
- Start servers for every project: turn on Settings → Language Servers → Start Language Servers for All Projects.

**Built-in servers**

When no command is set, Winc uses the first installed server in this table.

| Language | Servers |
| --- | --- |
| Rust | `rust-analyzer` |
| Python | `basedpyright-langserver`, `pyright-langserver`, `ty`, `pylsp` |
| C, C++ | `clangd` |
| Go | `gopls` |
| TypeScript, JavaScript | `typescript-language-server` |
| Vue | `vue-language-server` |
| LaTeX | `texlab` |
| Lua | `lua-language-server` |

`ruff` (Python), `oxlint` (TypeScript, JavaScript) and the native server of TypeScript 7 (`tsc --lsp --stdio`) are never chosen automatically. Select them in settings when you need them. Other languages, such as Java, have no built-in server. Use Custom Command….

**Configure in settings**

Under Settings → Language Servers, for each language you can:

- Pick the primary server, and use Add Server… to run more servers alongside it.
- Choose Custom Command… to use a server that is not built in.
- Choose Edit Server Settings… to change the settings of a server.

To add a language that is not listed, choose Add Language….

**Custom command**

Enter a program name or the absolute path of a program, optionally followed by arguments. Quote a path or argument that contains spaces, for example `"/opt/tools/server" "--flag value"`. Relative paths are not allowed. Winc does not look for programs in the project directory, so a project cannot run a program of the same name that it brings along.

You can also edit the config file. `lsp.commands` holds one command per language, or an array of commands: the first is the primary server and the others run alongside it. `false` or an empty array turns off servers for that language.

An entry in `lsp.commands` can also be an object with the program, arguments and environment variables, for example `{ "command": "ruff", "args": ["server"], "env": { "RUFF_CACHE_DIR": ".cache" } }`; `args` and `env` can be omitted.

**Choosing a server for a project**

A project can choose the server for a language in `.winc/config.json` with `lsp.select`, either a server program name or `"environment"`:

```json
{
  "lsp": {
    "select": {
      "python": "environment",
      "rust": "rust-analyzer"
    }
  }
}
```

- For a program name, Winc first looks among the commands you configured for that language, then in the built-in server table when no command is configured. If the name matches nothing, Winc uses the default server and shows one notice in the status bar.
- For `"environment"`, Winc looks for a built-in server in local folders of the project such as `.venv/bin`, `venv/bin` and `node_modules/.bin`. This lookup is local only; remote and WSL projects keep the default search.
- A server chosen by a project counts as coming from the project and asks for confirmation before its first start. A project cannot use `lsp.select` to supply a new program path, arguments or environment variables; its `lsp.servers` can only set `settings` and `initializationOptions`, and changing them asks again before the server next starts.

See [Appendix D](#ch-appendix-d) for `lsp.servers`, `lsp.select` and the rest of the project config.

**Status bar**

The status bar shows the state of the current server:

- "Searching…", "Starting…": Winc is looking for the program or starting it.
- "Not found": the program was not found. Check that it is installed and that you can run it in a terminal.
- "Could not start": the program was found but failed to start. The reason is shown in the hover tip.
- Once the server is ready, the number of errors and warnings.

Click the server in the status bar and choose Show Problems to list diagnostics, or Show Server Log to see the output of the server. Start Language Server, Stop Language Server and Restart Language Server are also available as commands.

![The status bar shows the server name and the number of errors and warnings. The problem at the caret appears as a card](/manual/images/en/lsp-problem.png)

![The menu that opens when you click the server in the status bar](/manual/images/en/lsp-menu.png)

**Common actions**

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Next problem | `F2` | `F2` |
| Previous problem | `⇧F2` | `Shift+F2` |
| Show language server hover | `F1` | `Ctrl+Q` |
| Trigger completion | `⌃Space` | `Ctrl+Space` |
| Show code actions (quick fixes, imports) | `⌥Enter` | `Alt+Enter` |
| Rename symbol | `F2` | `F2` |

When Inlay Hints is on under Settings → Language Servers, the editor shows the inline hints that the server provides. Language servers don't support large files.

![The Language Servers settings page](/manual/images/en/settings-language-services.png)

**Example: Python (Pyright)**

1. Run `npm install -g pyright`.
2. In a terminal, run `where.exe pyright-langserver` (Windows) or `which pyright-langserver` (macOS, Linux) to check that it can be found. If the status bar still shows "Not found", quit and reopen Winc.
3. Python already has built-in servers, so Winc picks it automatically. You can also choose `pyright-langserver` on the Python row under Settings → Language Servers.
4. Create `demo.py` in a project with `count: int = "three"` and enable language servers. Show Problems in the status bar should list one type error.

**Example: Java (JDT LS)**

Java has no built-in server, so you need a custom command.

1. Download and unpack the Eclipse JDT Language Server. `jdtls` in its `bin` directory is the launch script. It needs Python 3 and the JDK version that JDT LS requires.
2. Under Settings → Language Servers, choose Add Language… and select Java.
3. On the Java row, choose Custom Command… and enter `python "/opt/jdtls/bin/jdtls"`, with the path of your unpacked copy.
4. The first start may take a while.

<a id="ch-13"></a>

## 13. Personalization

<a id="s-13-1"></a>

### 13.1 Settings

Press `⌘,` (`Ctrl+Alt+S` on Windows and Linux) to open Settings. The categories on the left contain the following:

| Category | Contents |
| --- | --- |
| General | Interface language and zoom, startup behavior, saving and quitting, auto save, updates, importing and exporting settings |
| Appearance | Mode (match system, light or dark), light and dark themes, app icon, interface font, interface elements, background image |
| Editor | Editor font and size, line height, ligatures, caret and smooth caret, indentation, word wrap, rulers, brackets and auto pairing, whitespace, minimap, sticky scroll, Vim mode |
| Files | Tabs, file tree sorting and exclusions, sidebar, outline, preview tabs, dropping folders |
| Markdown | Preview font, split position, writing shortcuts, focus and typewriter modes, formatting toolbar, text width, pasted images, LaTeX program |
| Formatting | Format and fix on save, formatting and fixing tools for each language |
| Language Servers | Automatic start, servers for each language, inlay hints |
| Git | Current line blame, commit history, line counts, diff display, tree view for changes, pull method, confirmation before push, log placement, opening worktrees, repository scan depth |
| Terminal | Default shell, panel and tab position, font, copy on select, right-click behavior, confirmation before closing, shell integration |
| Remote | Remember SSH passwords, Git identity, default server directory and default environment variables, host settings |
| AI | Commit message generation, service URL, API key, API protocol, model, timeout, certificate verification, request headers |
| Modules | Turn Git, the terminal, SSH remote, language servers and plugins on or off |
| Shortcuts | Keymap, searching shortcuts, recording keys, importing and exporting |
| About | Version, updates and release notes |

![The Appearance settings page, for choosing the mode and theme](/manual/images/en/settings-appearance.png)

![The Editor settings page, for the font, caret and display options](/manual/images/en/settings-editor.png)

![The Files settings page, for tabs, the file tree and the sidebar](/manual/images/en/settings-files.png)

![The Markdown settings page, for preview and writing options](/manual/images/en/settings-markdown.png)

![The Terminal settings page, for the default shell and panel](/manual/images/en/settings-terminal.png)

![The Git settings page, for diff, pull and log options](/manual/images/en/settings-git.png)

![The Modules settings page, for turning optional features on or off](/manual/images/en/settings-modules.png)

![The About page, showing the version and update status](/manual/images/en/settings-about.png)

Settings open in their own window: all editor windows share one Settings window, and opening it again brings it to the front. Its position and size are remembered and scale with Zoom; files opened from Settings, such as release notes or plugin docs, open in the most recently used editor window.

<a id="s-13-2"></a>

### 13.2 Interface Language and Zoom

Under Settings → General, choose the interface language: Simplified Chinese, English or System Default. The settings page switches to the new language immediately.

Under Interface, Zoom enlarges or reduces the whole window. You can also run Zoom In, Zoom Out and Reset Zoom from the command palette. With the IntelliJ IDEA keymap, Zoom In is `⌃⌥=`, Zoom Out is `⌃⌥-`, and Reset Zoom is `⌃⌥0`; on Windows these are `Shift+Alt+=`, `Shift+Alt+-` and `Shift+Alt+0`, and on Linux they are `Ctrl+Shift+Alt+=`, `Ctrl+Shift+Alt+-` and `Ctrl+Shift+Alt+0`. Increase Font Size, Decrease Font Size and Reset Font Size change only the editor font size.

![The General settings page, showing the interface language and zoom](/manual/images/en/settings-general.png)

<a id="s-13-3"></a>

### 13.3 Themes and Appearance

Winc includes more than ten themes, in light and dark groups. These include the following families:

- **Winc.** The default dark theme, Winc Night (Winc 夜航), and the default light theme, Winc Day (Winc 晴昼), and their variants such as Winc Paper (Winc 宣纸).
- **Veil.** Night Veil (夜幕), Umber Veil (檀幕), Snow Veil (雪幕) and Linen Veil (纱幕). They suit background images.

To choose a theme:

1. Under Settings → Appearance, choose the Mode: match system, light or dark.
2. Choose a color scheme under Light Theme or Dark Theme. The interface updates as soon as you select it.

To import a theme from VS Code, run Import VS Code Color Theme…, select a local theme file, and then choose Save and Apply, Save a Copy and Apply, or Replace Existing Theme and Apply. Rules and styles that cannot be mapped are skipped, and the import result shows how many were skipped.

Run New Theme to create a theme file in the user theme folder. Colors you do not write inherit from the base theme, and the theme takes effect as soon as you save the file.

Colors in a custom theme accept `#RGBA` and `#RRGGBBAA` with alpha; saving a theme file reloads it immediately and reports problems in that theme file only.

The Appearance page also sets the interface font, size, weight and zoom, adjusts the parts of the interface, and sets a background image with its opacity and display mode (fill, fit, stretch or tile).

<a id="s-13-4"></a>

### 13.4 Shortcuts

Under Settings → Shortcuts, you can:

- **Choose a keymap.** The default is IntelliJ IDEA. VS Code and Eclipse are also available. When you switch, the shortcut of each command changes with the keymap.
- **Search shortcuts.** Type a command name or a key to find the matching command.
- **Change a shortcut.** Right-click a command and choose Change Shortcut…, then press the new key combination. Add Shortcut… adds another key to the same command, and Remove Shortcut removes one.
- **Restore defaults.** Choose Restore Default for one command, or Restore All Default Shortcuts to undo every change.
- **Import shortcuts from another editor.** Import a keymap from another editor installed on this computer.
- **Record keys.** Run Record Keys, press a key in the window, and Winc shows its name, which is useful when you set a shortcut.
- **Mouse buttons.** The middle, back and forward mouse buttons can also be bound to commands.

![The Shortcuts settings page, for choosing a keymap and searching shortcuts](/manual/images/en/settings-keys.png)

<a id="s-13-5"></a>

### 13.5 Editor Settings

Under Settings → Editor, you can adjust how the editor looks:

- **Font.** Font, size, line height, weight and ligatures. Italic Comments makes comments italic.
- **Caret.** The caret style (line, block or underline), caret blinking, and smooth caret (off, snappy or gliding).
- **Indentation.** The tab width.
- **Display.** How whitespace is shown (none, boundary, selection, leading, trailing or all), line endings, line numbers, word wrap, rulers, the minimap, the marker for unsaved changes, and full display of long lines.
- **Brackets.** Bracket pair guides (off, active or all), horizontal guides, and highlighting of the active bracket pair.
- **Auto pairing.** Adds the closing half of brackets and quotes, including Chinese brackets and quotes, when you type the opening half.
- **Sticky scroll.** Keeps the current function, class or heading fixed at the top while you scroll.
- **Motion.** Smooth Scrolling and Animations can be turned off.
- **Vim mode.** See [section 6.8](#s-6-8).

<a id="s-13-6"></a>

### 13.6 General Settings

Under Settings → General, you can also set:

- **Startup.** Restore Previous Window, and Startup View, which chooses the start page, a new file or a new terminal when nothing is restored.
- **New files.** Default Language decides the language of new untitled files. Detect Language on Paste lets an empty untitled file detect its language from the pasted content.
- **Saving and quitting.** Auto Save, Hot Exit, Confirm Before Closing, Quit When Last Window Closes, and Close Empty Windows Automatically.
- **System title bar.** Uses the system title bar instead of Winc's own.
- **Updates.** Check for Updates Automatically.
- **Network.** The proxy setting.

<a id="s-13-7"></a>

### 13.7 Export and Import Settings

Under Settings → General, Export Settings saves your settings and shortcuts to a file, so you can import them on another device. Import Settings replaces the current settings with the contents of an exported file. The previous settings are saved as a backup.

Settings are stored in `config.json` in the user configuration folder:

- macOS: `~/Library/Application Support/winc/config.json`
- Windows: `%APPDATA%\winc\config.json` (the portable version stores it in a `data` folder next to `winc.exe`)
- Linux: `~/.config/winc/config.json` (if `XDG_CONFIG_HOME` is set, the `winc` folder inside it is used)

Project-specific settings are stored in `.winc/config.json` in each workspace folder (the opened folder and added folders), and can set `format`, `files`, `plugins.active`, `lsp.servers` and `lsp.select`; the file can be shared with the repository. See [Appendix D](#ch-appendix-d) for the full structure of `config.json`, project settings and examples.

<a id="ch-14"></a>

## 14. Command Line

<a id="s-14-1"></a>

### 14.1 Common Commands

```bash
winc .                  # Open the current folder
winc -a .               # Add the current folder to the current window
winc file.rs:12:5       # Open a file at a given line and column
winc --wait file        # Wait until the tabs are closed before exiting, for example as the Git editor
cargo build 2>&1 | winc -   # Read from standard input
```

| Option | Effect |
| --- | --- |
| `-a`, `--add` | Adds a folder to the project in the current window |
| `-w`, `--wait` | Waits until all the given files are closed before exiting |
| `-d`, `--diff` | Compares two files side by side |
| `-m`, `--merge` | Performs a three-way merge; requires three versions of the file |
| `-` (hyphen) | Reads content from standard input |
| `-n`, `--new-instance` | Opens a new window in the current process instead of the running Winc |
| `-h`, `--help` | Shows help |
| `-v`, `--version` | Shows the version number |

`--wait` cannot be combined with `--add`, `--diff`, `--merge` or `-`.

<a id="s-14-2"></a>

### 14.2 Install the Command

Homebrew, the Windows installers, winget, Scoop, and the deb, rpm and Arch packages add `winc` to `PATH`. The portable ZIP does not.

- On macOS, choose Winc → Install winc Command… from the menu bar, or run Shell Command: Install winc Command from the command palette.
- To remove the command, run Shell Command: Uninstall winc Command. If the location of `winc` is already used by another program, Winc does not change it.

On macOS, the app is started by the system and does not inherit environment variables from your shell. To keep them, use `winc --new-instance`.

<a id="ch-15"></a>

## 15. Frequently Asked Questions

<a id="s-15-1"></a>

### 15.1 Git or the Terminal Is Not Available

Git, the terminal, SSH remote and language servers must be turned on under Settings → Modules. If Git still does not work after you turn it on, check that the current folder belongs to a Git repository.

<a id="s-15-2"></a>

### 15.2 "The current folder is not a Git repository"

Winc recognizes only folders that contain `.git`. Open the folder that contains the repository, or run Git: Add Repository… to add it. To create a new repository, run Git: Initialize Repository.

<a id="s-15-3"></a>

### 15.3 "Terminal component not found"

The terminal component is part of the Winc installation. Reinstall Winc. If you installed Winc with a package manager, run the update command of that package manager.

<a id="s-15-4"></a>

### 15.4 Search Does Not Find the Expected Results

- Search respects `.gitignore`, so ignored files do not appear in the results.
- Check Excluded Files under Settings → Files.
- Check the Include and Exclude fields under Filter Files. A pattern there may hide the files.
- Check that the Match Case, Whole Word and Regular Expression toggles in the find bar are set as you expect.
- Under Settings → Files, check that the folder containing the target file is part of the workspace.

<a id="s-15-5"></a>

### 15.5 A File Does Not Preview

- Encrypted or damaged documents cannot be previewed, and the preview shows the reason.
- Very large or unsupported images also show the reason.
- LaTeX previews require a LaTeX program. Check the program path under Settings → Markdown.

<a id="s-15-6"></a>

### 15.6 A File Cannot Be Saved

- Check whether another program is using the file.
- If the file was changed outside Winc, choose how to resolve the difference as described in [section 6.7](#s-6-7).
- When the file is read-only, the status bar shows "Read only."

<a id="s-15-7"></a>

### 15.7 A Shortcut Does Nothing or Conflicts

In the same context, one key can be bound to only one command. Search for the key under Settings → Shortcuts to see which command uses it, and change the binding.

<a id="s-15-8"></a>

### 15.8 A Replacement Cannot Be Undone

Files that are not open are changed directly by Replace in Files, and the change cannot be undone. Check the results before you replace, and back up your work or commit it to version control first when necessary.

<a id="s-15-9"></a>

### 15.9 Commit Message Generation Is Unavailable

Enter the service URL, API key and model under Settings → AI.

<a id="s-15-10"></a>

### 15.10 Where to Check the Version and Updates

Under Settings → About, you can see the version number, check for updates and read the release notes.

<a id="ch-16"></a>

## 16. Recently Added Features

This chapter lists features added in recent releases, grouped by area. Each item links to the section with the details.

### 16.1 Editing and Files

- **Paths in Go to File.** Go to File opens an absolute path or a path that starts with `~/`, with an optional line and column. It also works when no folder is open. [Section 4.2](#s-4-2)
- **Prefilled from the selection.** The selected text becomes the initial input when Go to File opens. [Section 4.2](#s-4-2)
- **File tree filter.** The file tree can be filtered by name. [Section 8.1](#s-8-1)
- **Hover details.** Hovering over a file in the file tree shows its size and modification time. [Section 8.3](#s-8-3)
- **Saving untitled tabs to a folder.** Drag an untitled tab onto a folder in the file tree to save it there. [Section 4.1](#s-4-1)
- **Files in project location.** At launch, and after a folder is added, files open at their location in the project. [Section 4.1](#s-4-1)
- **Auxiliary tab placement.** The outline and pinned results can be placed in either panel and dragged between panels. Winc remembers the panel layout of each project. [Chapter 3](#ch-3)
- **Outline position.** The outline can be placed to the right of the editor. The outline of the Markdown preview can be turned off to show more content. [Section 8.3](#s-8-3)
- **Pinned results.** Bookmarks, references and definitions can be pinned to the bottom panel. [Section 4.4](#s-4-4)
- **Selection line count.** The status bar shows how many lines a selection spans. [Section 3.1](#s-3-1)
- **Faster wheel scrolling.** Hold `Alt` to scroll faster with the mouse wheel.
- **Auto pairing.** Quotes after a Python string prefix are paired, brackets inside strings are paired correctly, and a closing bracket before a closing quote is skipped. [Section 13.5](#s-13-5)
- **Trailing whitespace and final newline on save.** The settings `files.trimTrailingWhitespace` and `files.insertFinalNewline` are off by default. [Section 6.4](#s-6-4)
- **Save Without Formatting.** Skips formatting, fixing and tidying for one save. [Section 6.4](#s-6-4)
- **Vim in Find in Files.** The Find in Files dialog supports Vim normal mode. Pressing `/` opens the find bar without searching the word under the caret, so it opens faster. [Section 6.8](#s-6-8)
- **Select all matches.** Select All Find Results in the find bar prepares a batch edit. [Section 5.1](#s-5-1)
- **Terminal panel button.** A status bar button reopens the other terminal panel. [Section 10.1](#s-10-1)
- **Windows without a folder.** A window without a folder closes together with its last tab. [Section 13.6](#s-13-6)
- **Keep on top.** Toggle Always on Top keeps the window above other windows.
- **Menu bar commands.** On macOS, the menu bar offers command menus, and common commands show their shortcuts.
- **Recent items.** The start page can search recent projects and folders, show recent files, name recent folders, and clear or remove recent entries. [Section 2.2](#s-2-2)
- **Keymaps.** The Eclipse keymap is available, and more commands can be bound to shortcuts. [Section 13.4](#s-13-4)
- **Non-Latin keyboard layouts.** Shortcuts match by key position, so Ctrl shortcuts also work on keyboard layouts that are not Latin.
- **Scrollbars.** Pickers and search results have scrollbars.
- **Command line folders.** The command line can add a local folder to the current project. [Section 14.1](#s-14-1)
- **Windows from the Dock.** A window opened from the Dock comes to the front.
- **Discard changes on tab close.** With "Discard Changes on Tab Close" on, closing tabs with unsaved changes does not ask. Quitting still asks. [Section 6.4](#s-6-4)
- **Open outside files in a new window.** With "Open Outside Files in New Window" on, files outside every folder open in a window without a folder, or in a new window. Files inside a window's folder still open there. [Section 13.6](#s-13-6)
- **Recent items settings.** "Record Recent Folders" and "Record Recent Files" stop new items from joining the recent list. Entries already there stay. [Section 13.6](#s-13-6)
- **Startup View.** Choose the start page, a new file or a new terminal for launch and new windows when nothing is restored. [Section 13.6](#s-13-6)
- **Paragraph commands.** "Move Cursor to Previous Paragraph", "Move Cursor to Next Paragraph", "Select to Previous Paragraph" and "Select to Next Paragraph" have no default shortcut. [Section 6.2](#s-6-2)
- **Toggle Block Comment.** `Shift+Alt+A` (`⇧⌥A` on macOS) wraps the selection in a block comment. [Section 6.1](#s-6-1)
- **Empty-line comments.** Toggle Line Comment on a selection of empty lines inserts the comment marker.
- **Word movement.** A single punctuation mark moves together with the word beside it.
- **Save and Save As in the tab menu.** "Save" and "Save As…" act on the tab you clicked, and "Save" covers every selected tab. [Section 4.5](#s-4-5)
- **Alt shortcuts in the close dialog.** On Windows, the unsaved-changes dialog accepts `Alt+S` and `Alt+N`.
- **Whitespace boundary mode.** The whitespace setting has a boundary mode, which marks everything except single spaces between words. [Section 13.5](#s-13-5)

### 16.2 Markdown and Previews

- **Task checkboxes.** Toggle Markdown Task Checkbox (`⌥⌘X`, `Alt+X` on Windows and Linux) toggles the checkbox on the current line or the selected lines. It can be undone in one step. [Section 7.2](#s-7-2)
- **Strict line breaks.** The setting `markdown.strictLineBreaks` joins single line breaks in paragraphs and list items. A line ending with two spaces or a backslash still breaks. [Section 7.4](#s-7-4)
- **Vertical bars in math.** Paired vertical bars `|…|` in formulas render correctly.
- **Mermaid files.** `.mmd` and `.mermaid` files can be previewed and highlighted. [Section 7.4](#s-7-4)
- **Preview split position.** The split preview can be placed above or below the source. [Section 7.1](#s-7-1)
- **Running code blocks.** Shell code blocks in the Markdown preview can be sent to the terminal. [Section 10.5](#s-10-5)
- **Pasted image folder.** The folder for pasted Markdown images is a setting under Settings → Markdown. [Section 7.6](#s-7-6)
- **Animated caret.** The Markdown preview can show an animated caret. [Section 13.5](#s-13-5)
- **LaTeX focus mode.** Toggle LaTeX: Focus Mode, with the setting `latex.focusMode`. [Section 7.7](#s-7-7)
- **Block handle menu.** Clicking a block handle opens a menu with a 2 × 6 quick-convert grid, a "Convert to Callout" submenu and editing commands. [Section 7.3](#s-7-3)
- **Quick-command grid.** The `/` menu shows the common block commands as a 2 × 6 grid. Heading 6 is in both grids. [Section 7.3](#s-7-3)
- **Code language dropdown.** Code blocks in the editable preview show their language at the top-left, and you can change it there. [Section 7.3](#s-7-3)
- **Heading numbers.** "Number Headings" numbers headings hierarchically (1, 1.1, 1.1.1) in the preview and its outline. The source text does not change. [Section 7.5](#s-7-5)
- **Wide tables.** "Keep Tables Within Text Width" keeps wide tables within the text width, wrapping cells and scrolling columns that still do not fit. [Section 7.5](#s-7-5)
- **Triple click and drag.** A triple click selects a line in the preview, and dragging after a double or triple click extends the selection by word or line. [Section 7.1](#s-7-1)
- **PDF on Linux.** PDF files preview on Linux with `poppler-utils`. If it is not installed, the PDF tab shows how to install it, with a Retry button. [Section 7.7](#s-7-7)

### 16.3 Languages and Language Servers

- **Several servers per language.** A language can use several language servers. The Vue language server 3 can run with a paired TypeScript server. Language servers also run in WSL and SSH projects. [Section 12.2](#s-12-2)
- **Inlay hints.** The editor shows inlay hints from the language server. [Section 12.2](#s-12-2)
- **Settings file.** Language servers can be configured in the settings file `config.json`. [Section 13.7](#s-13-7)
- **Syntax highlighting.** Cangjie source files (`.cj`) are highlighted. Verilog, GDScript, Nushell and Device Tree are highlighted too. [Chapter 1](#ch-1)
- **Makefiles.** Files with the `.mak` extension are recognized as Makefiles.
- **Inline diagnostics.** "Inline Diagnostics" shows the message of the most severe error or warning at the end of its line, with a tint on the line. [Section 12.2](#s-12-2)
- **Errors from failed commands.** "Mark Command Errors" marks the code lines that the output of a failed command points to. [Section 10.6](#s-10-6)
- **Pull diagnostics.** Servers that report errors only on request, such as `tsgo` and `tsrs`, show their errors in files. [Section 12.2](#s-12-2)
- **Go to Implementation.** Shows implementations for servers that support them. One result jumps directly; several open a list. [Section 12.2](#s-12-2)
- **Server settings.** "Edit Server Settings…" fills in the settings section that a built-in server reads. [Section 12.2](#s-12-2)
- **Turning off defaults.** Write `false` in `lsp.commands`, `format.commands` or `format.fixCommands` to turn off a default language server, formatter or fixer. [Section 12.2](#s-12-2)
- **TypeScript 7 and oxc tools.** The Language Servers page offers the TypeScript 7 preset `tsc --lsp --stdio`. The oxfmt formatter and the oxlint language server are available. [Section 12.2](#s-12-2)
- **Window requests.** A language server can ask Winc to open a file and select a range. [Section 12.2](#s-12-2)
- **Automatic fallback.** When an automatically chosen server fails to start, Winc tries the other candidates for the rest of the session. [Section 12.2](#s-12-2)
- **Color swatches.** "Color Swatches" shows a swatch before color values, and can be turned off. [Section 13.5](#s-13-5)
- **Hover cards above the line.** "Show Hover Cards Above" places symbol and problem cards above the line when they fit there. [Section 13.5](#s-13-5)
- **More languages.** D, assembly, GLSL, HLSL, WGSL, Solidity, Justfile, Vim Script, Nginx, Prisma, Jinja, MDX and reStructuredText are highlighted. `.gitattributes` and `CODEOWNERS` files have their own highlighting. [Chapter 1](#ch-1)

### 16.4 Git

- **Compare from the fork point.** Git: Compare with Branch… compares the changes made on the current branch since the branches forked. The log details name both sides, and you can swap them to see the changes the other branch brings. [Section 9.1](#s-9-1)
- **Remote web links.** The commit and branch context menus can open the matching page in your browser, or copy its link. GitHub, GitLab, Bitbucket, Gitea and Forgejo are supported. For a self-hosted domain, set its platform in `git.forges`. [Section 9.1](#s-9-1)
- **Pull and push from branch menus.** The branch context menu has Pull and Push, including for local branches that are not checked out. Pull is hidden when the repository has no remote. [Section 9.3](#s-9-3)
- **Discard checked changes.** The commit panel can discard the changes you have checked. [Section 9.2](#s-9-2)
- **Fix problems before committing.** Problems can be fixed before a commit. [Section 9.2](#s-9-2)
- **Ahead and behind counts.** The Git log shows the number of commits ahead and behind beside branch names. [Section 9.1](#s-9-1)
- **Branch search.** The Git log can search branches, and its header is split into two parts. [Section 9.1](#s-9-1)
- **Expand and collapse.** All folders in the file trees of the Git log can be expanded or collapsed at once. [Section 9.1](#s-9-1)
- **Squash commits.** A selected range of commits in the log can be squashed into one. [Section 9.2](#s-9-2)
- **Three-pane merge review.** Merge commits can be reviewed in a three-pane view. [Section 9.5](#s-9-5)
- **Code review refs.** Commits can be pushed to code review refs, such as `refs/for/<branch>`. Run configurations of each folder can be listed and run. [Section 9.3](#s-9-3) and [Section 10.3](#s-10-3)
- **Homebrew.** On macOS, Winc can be installed with `brew install --cask winc`. [Section 2.1](#s-2-1)
- **Combined changes.** Selecting a range of commits in the log shows their combined changes. Ctrl/⌘ multi-select merges the file lists of the selected commits. [Section 9.1](#s-9-1)
- **File history diffs.** In panel mode, selecting a commit in file history previews the file's diff. [Section 9.1](#s-9-1)
- **Blame hover diffs.** The inline blame hover card shows the diff of that line's commit, and the pointer can move into it. [Section 9.1](#s-9-1)
- **Edit commit messages in Winc.** Run `winc --wait` in the built-in terminal to edit the commit message in a Winc tab. "Edit Commit Messages in Winc" (`terminal.gitEditor`) makes new terminals use it. [Section 9.2](#s-9-2)
- **Commit prompt file.** `commit-prompt.md` replaces the built-in prompt for generated commit messages. [Section 9.7](#s-9-7)
- **Commit template.** An empty commit message box is filled from git's `commit.template`. [Section 9.2](#s-9-2)
- **Confirm before committing all.** When nothing is staged, committing asks to stage all changes, untracked files included. "Confirm Before Committing All" (`git.confirmCommitAll`) turns the question off. [Section 9.2](#s-9-2)
- **Pull button and Pull From, Push To.** A branch with incoming commits shows a pull button. The Git menu lists "Pull From" and "Push To", and shows where a push goes. [Section 9.3](#s-9-3)
- **Compare with Branch from the file tree.** A repository root offers "Compare with Branch…", and the empty area below the file tree offers "Show Log". [Section 9.1](#s-9-1)
- **Remote branches.** Remote branches can be deleted from the context menu, which also offers the same-named branch on the other side. [Section 9.4](#s-9-4)
- **Copy names from badges.** Clicking a branch or tag badge in the commit details copies its name. [Section 9.1](#s-9-1)
- **Log filters.** Filtering by author, text or date keeps the commit graph. "All branches" lists branches, remote branches, tags and `HEAD` only. Author filtering respects `.mailmap`. [Section 9.1](#s-9-1)

### 16.5 Terminal and Remote

- **Run selected code and statement mode.** See [Section 10.5](#s-10-5).
- **Program status indicators.** See [Section 10.6](#s-10-6).
- **Restored output.** When a folder is reopened, the previous terminal output is restored. [Section 10.4](#s-10-4)
- **Port forwarding.** Localhost links in SSH terminals forward the remote port automatically. [Section 10.8](#s-10-8)
- **Pasting images on remotes.** See [Section 10.9](#s-10-9).
- **Function keys for run configurations.** Function keys in the terminal can run and stop run configurations.
- **Paste files and images as paths.** Pasting copied files or an image into a terminal pastes their paths on every platform. [Section 10.9](#s-10-9)
- **Start Folder.** "Start Folder" (`terminal.startFolder`) sets where new terminals start when no folder is open. [Section 10.4](#s-10-4)
- **Terminal tab bar width.** When terminal tabs are on the right, drag the left edge of the tab list to resize it. [Section 10.1](#s-10-1)
- **Link destinations.** Hovering a terminal link shows where it goes. [Section 10.8](#s-10-8)
- **Per-host SSH settings.** `remote.hosts` holds the language servers, formatters, shell, environment and server folder for each host. [Section 11.1](#s-11-1)
- **Run configurations on remote hosts.** `.winc/run.json` is read from the host, and its configurations run there. [Section 11.1](#s-11-1)
- **Git Identity.** "Git Identity" (`remote.gitIdentity`) commits with this machine's name and email on hosts that have none. [Section 11.1](#s-11-1)
- **Port forwarding menu.** In a connected SSH workspace, the status item lists forwarded ports and offers "Forward a Port…". Saved forwards are restored when the host connects. [Section 10.8](#s-10-8)
- **Passphrases.** An SSH key passphrase can be remembered in the system keychain. [Section 9.3](#s-9-3)

### 16.6 Interface and Updates

- **Update button on the About page.** The Software Update button under Settings → About downloads and installs an update that has been found. The AppImage and Windows installers support this, and Winc restarts after the installation. [Section 2.3](#s-2-3)
- **Windows installer.** The installer waits for a running Winc to quit before it replaces files.
- **Scrolling settings categories.** In a short window, the list of settings categories can scroll.
- **Motion.** Motion effects can be turned off under Settings → Editor. [Section 13.5](#s-13-5)
- **Window buttons on Linux.** The window buttons follow the desktop's button layout, such as GNOME's, and move when the layout changes. [Section 13.3](#s-13-3)
- **Sticky folders and indent guides.** "Sticky Folders" and "Show Indent Guides" under Settings → Files → File Tree can be turned on or off. [Section 8.1](#s-8-1)

<a id="ch-17"></a>

## 17. Getting Help

- **Issues and suggestions.** Report problems in [GitHub Issues](https://github.com/DEEIX-AI/Winc/issues). Include the version, your operating system and the steps to reproduce the problem.
- **Release notes.** The [winc.si download page](https://winc.si/downloads) lists the changes in each version under Changelog.
- **Source code.** The [GitHub repository](https://github.com/DEEIX-AI/Winc) contains the source code and the contribution guide.
- **Discord community.** Join the Winc community on [Discord](https://discord.gg/6jd567tUkH); the link is also on the About page in Settings.

<a id="ch-plugins"></a>

## 18. Plugins

Winc includes a declarative plugin system that adds run buttons, build and test commands, problem matching, code snippets and custom settings for languages and toolchains. The official repository [DEEIX-AI/winc-plugins](https://github.com/DEEIX-AI/winc-plugins) provides 41 ready-to-use plugins.

<a id="s-18-1"></a>

### 18.1 Design and Security Model

- **Declarative manifests.** Plugins describe their commands, UI entry points, permissions and localized strings in `plugin.json`. They do not bundle an embedded scripting runtime or run idle background processes.
- **Uses tools you already have.** Plugins call compilers, package managers, `git`, `curl` and other programs already installed on your machine. They never download or install binaries themselves. Each plugin's `OVERVIEW.md` lists required tools and installation instructions for macOS, Linux and Windows.
- **Explicit permission approval.** Every plugin declares the external programs it may launch under `permissions`. Winc asks for your consent before starting them. Sensitive values (such as GitHub or GitLab tokens) use the `secret` setting type and are stored in the system keychain.

<a id="s-18-2"></a>

### 18.2 Installing, Updating and Managing

Open **Settings → Plugins** to manage plugins (requires Winc `0.2.713` or later; GitHub and GitLab plugins require `0.2.720` or later):

- **Community plugins or Git URL.** Browse the official repository under **Community plugins**, or choose **Add plugin → Install from Git URL** and enter `https://github.com/DEEIX-AI/winc-plugins`, then select the plugins you want to install.
- **ZIP archive or local folder.** Choose **Add plugin → Choose ZIP Archive** for offline installation, or register a local development folder while authoring a plugin.
- **Enable and configure.** Turn on installed plugins and approve the programs they request. Opening a plugin entry shows its `OVERVIEW.md`, `CHANGELOG.md`, plugin-specific settings and available updates.

<a id="s-18-3"></a>

### 18.3 Using Plugins

- **Plugin toolbar.** Shown directly below the editor tabs, displaying only the buttons relevant to the active file and workspace (such as run, build, test and check).
- **Command palette and shortcuts.** Every plugin command is available from context menus and the command palette. Language plugins keep `⌃⌥N` (`Ctrl+Alt+N`) for running the current file, and any command can be rebound under **Settings → Shortcuts**.
- **Project awareness and problem matching.** Project commands appear only when matching files exist in the workspace (for example `Cargo.toml`, `pom.xml` or `package.json`). Compiler and linter output is matched to file paths and line numbers for quick navigation.

<a id="s-18-4"></a>

### 18.4 Official Plugins

#### Languages (26)

| Plugin | Id | What it adds |
| --- | --- | --- |
| C & C++ | `winc.c-cpp` | Compile, run and check files, sanitizers, compiler errors, snippets |
| Dart & Flutter | `winc.dart` | Run, test, analyze and format Dart; run, test and build Flutter |
| Elixir | `winc.elixir` | Run scripts, Mix compile, test and run, Phoenix server |
| Erlang | `winc.erlang` | Run escripts, rebar3 compile, tests and shell |
| Fortran | `winc.fortran` | Compile and run with gfortran, fpm build, run and test |
| Go | `winc.go` | Run, test at cursor, build, vet, generate, snippets |
| Haskell | `winc.haskell` | Run with runghc, Cabal and Stack build, run and test |
| Java | `winc.java` | Run source files, javac checks, JShell, snippets |
| JavaScript & TypeScript | `winc.javascript` | Run JS and TS, scripts, tests, ESLint, Prettier, snippets |
| Julia | `winc.julia` | Run files and projects, instantiate, run tests |
| Kotlin | `winc.kotlin` | Compile and run files, run Kotlin scripts |
| Lua | `winc.lua` | Run with Lua or LuaJIT, LuaRocks make |
| Nim | `winc.nim` | Compile and run, nimble build and test |
| OCaml | `winc.ocaml` | Run with the toplevel, dune build, exec, test and format |
| Perl | `winc.perl` | Run scripts, syntax check, prove |
| PHP | `winc.php` | Run files, built-in server, Composer, PHPUnit |
| Python | `winc.python` | Run, test at cursor, Ruff, mypy, venv, uv, Poetry, snippets |
| R | `winc.r` | Run scripts, R console, renv restore, R Markdown |
| Ruby | `winc.ruby` | Run files, Bundler, Rake tasks and tests |
| Rust | `winc.rust` | Cargo run, test at cursor, Clippy, check, doc, snippets |
| Scala | `winc.scala` | Run with Scala CLI, sbt compile, run and test |
| Shell Scripts | `winc.shell` | Run sh, bash, zsh and PowerShell scripts, ShellCheck |
| Swift | `winc.swift` | Run files, Swift package build, run and test |
| Zig | `winc.zig` | Run files, zig build, run, test and format |
| .NET | `winc.dotnet` | Run, build, test and watch C#, F# and VB projects, run C# files |
| MPI | `winc.mpi` | Compile with mpicc or mpicxx, run with mpirun or mpiexec |

#### Runtimes and Build Tools (8)

| Plugin | Id | What it adds |
| --- | --- | --- |
| Bazel | `winc.bazel` | Build, test and run targets with bazelisk or bazel |
| Bun | `winc.bun` | Run files, bun test, install and package scripts |
| CMake | `winc.cmake` | Configure, presets, build, test, install and run |
| Deno | `winc.deno` | Run files, test, tasks, check, lint and fmt |
| Gradle | `winc.gradle` | Build, test and run with the Gradle Wrapper or gradle |
| Make | `winc.make` | Build, targets, clean and test |
| Maven | `winc.maven` | Build, test and package with the Maven Wrapper or mvn |
| Meson | `winc.meson` | Set up, compile, test and list targets |

#### Tools (7)

| Plugin | Id | What it adds |
| --- | --- | --- |
| Docker | `winc.docker` | Build, check and run images, Compose, containers, snippets |
| GitHub | `winc.github` | Publish, clone, open pages, permalinks, pull requests, gists (Winc `0.2.720+`) |
| GitLab | `winc.gitlab` | Publish, clone, open pages, permalinks, merge requests, snippets (Winc `0.2.720+`) |
| Kubernetes | `winc.kubernetes` | Apply, diff and delete manifests, logs, contexts, snippets |
| LaTeX | `winc.latex` | Build PDF with latexmk, rebuild on save, clean |
| Markdown Export | `winc.markdown-export` | Export Markdown to HTML, PDF and Word with pandoc |
| Terraform | `winc.terraform` | Init, validate, plan, apply, format, workspaces, OpenTofu |

<a id="s-18-5"></a>

### 18.5 Authoring a Custom Plugin

Run **New Plugin** from the command palette to scaffold a starter folder, or create one with the following structure:

```text
my-plugin/
├── plugin.json     # Manifest (id, version, permissions, commands, buttons, settings, problemPatterns)
├── OVERVIEW.md     # Plugin overview and external tool installation guide
├── CHANGELOG.md    # Release history
├── locales/        # Localized strings (e.g. en-US.json, zh-CN.json)
├── icons/          # Custom SVG icons (or reuse built-in icons such as winc:run)
└── snippets/       # Optional code snippets (JSON)
```

- **Safe argument passing.** When invoking `sh` or `powershell`, pass Winc variables (`${file:path}`, `${input:*}`, `${setting:*}`) as separate positional arguments or environment variables rather than interpolating them into `-c` / `-Command` script strings.
- **Local development.** Register your folder as a development plugin in **Settings → Plugins** to test changes immediately.
- **Language extensions.** A plugin language can use multi-part extensions such as `blade.php` or `test.ts`, and `when` conditions accept them too. With `extends`, it reuses a built-in language's highlighting and comment, indentation and quote settings while keeping its own language id.

<a id="ch-appendix"></a>

## Appendix A. Common Shortcuts

The table lists the shortcuts of common commands in the default IntelliJ IDEA keymap. The macOS shortcut comes first, and the Windows and Linux shortcut is in parentheses. A few VS Code shortcuts follow the table.

| Command | macOS (Windows and Linux) |
| --- | --- |
| Show All Commands | `⇧⌘A` (`Ctrl+Shift+A`) |
| Go to File | `⇧⌘O` (`Ctrl+Shift+N`) |
| Go to Line | `⌘L` (`Ctrl+G`) |
| Go to Symbol in File | `⌘F12` (`Ctrl+F12`) |
| Go to Definition | `⌘B` (`Ctrl+B`) |
| Go to Implementation | `⌥⌘B` (`Ctrl+Alt+B`) |
| Go to Type Definition | `⇧⌘B` (`Ctrl+Shift+B`) |
| Go to Supertypes | `⌘U` (`Ctrl+U`) |
| Switch Header/Source | `⌥O` (`Alt+O`) |
| Find References | `⌥F7` (`Alt+F7`) |
| Back / Forward | `⌥⌘←` / `⌥⌘→` (`Ctrl+Alt+←` / `Ctrl+Alt+→`) |
| Open Recent File | `⌘E` (`Ctrl+E`) |
| Settings | `⌘,` (`Ctrl+Alt+S`) |
| New File | `⌘N` (`Alt+Insert`) |
| Save | `⌘S` (`Ctrl+S`) |
| Close Tab | `⌘W` (`Ctrl+F4`) |
| Switch Tab (most recently used) | `Ctrl+Tab` (`Ctrl+Tab`) |
| Show or Hide Sidebar | `⇧⌘F12` (`Ctrl+Shift+F12`) |
| Show Files / Show Outline | `⌘1` / `⌘7` (`Alt+1` / `Alt+7`) |
| Focus or Hide Terminal | `⌥F12` (`Alt+F12`) |
| Find | `⌘F` (`Ctrl+F`) |
| Replace | `⌘R` (`Ctrl+R`) |
| Find Next / Previous | `⌘G` / `⇧⌘G` (`F3` / `Shift+F3`) |
| Find in Files | `⇧⌘F` (`Ctrl+Shift+F`) |
| Replace in Files | `⇧⌘R` (`Ctrl+Shift+R`) |
| Undo / Redo | `⌘Z` / `⇧⌘Z` (`Ctrl+Z` / `Ctrl+Shift+Z`) |
| Delete Line | `⌘⌫` (`Ctrl+Y`) |
| Copy Line Down | `⌘D` (`Ctrl+D`) |
| Move Line Up / Down | `⇧⌥↑` / `⇧⌥↓` (`Shift+Alt+↑` / `Shift+Alt+↓`) |
| Toggle Line Comment | `⌘/` (`Ctrl+/`) |
| Toggle Block Comment | `⇧⌥A` (`Shift+Alt+A`) |
| Expand / Shrink Selection | `⌥↑` / `⌥↓` (`Ctrl+W` / `Ctrl+Shift+W`) |
| Add Selection to Next Match | `⌃G` (`Alt+J`) |
| Select All Occurrences | `⌃⌘G` (`Ctrl+Shift+Alt+J`) |
| Keep Only Primary Cursor | `Esc` |
| Toggle Bookmark / List Bookmarks | `F3` / `⌘F3` (`F11` / `Shift+F11`) |
| Fold / Unfold | `⌘-` / `⌘=` (`Ctrl+-` / `Ctrl+=`) |
| Fold All / Unfold All | `⇧⌘-` / `⇧⌘=` (`Ctrl+Shift+-` / `Ctrl+Shift+=`) |
| Format Document | `⌥⌘L` (`Ctrl+Alt+L`) |
| Next / Previous Problem | `F2` / `⇧F2` (`F2` / `Shift+F2`) |
| Rename Symbol | `F2` (`F2`) |
| Code Actions | `⌥Enter` (`Alt+Enter`) |
| Show Language Server Hover | `F1` (`Ctrl+Q`) |
| Next / Previous Change (diff) | `F7` / `⇧F7` (`F7` / `Shift+F7`) |
| Git: Show Log | `⌘9` (`Alt+9`) |
| Git: Show Changes | `⌘0` (`Alt+0`) |
| Git: Commit | `⌘K` (`Ctrl+K`) |
| Git: Pull | `⌘T` (`Ctrl+T`) |
| Git: Push | `⇧⌘K` (`Ctrl+Shift+K`) |
| Git: Revert Change at Caret | `⌥⌘Z` (`Ctrl+Alt+Z`) |
| Run Current Configuration / Stop | `⌃R` / `⌘F2` (`Shift+F10` / `Ctrl+F2`) |
| Zoom In / Zoom Out | `⌃⌥=` / `⌃⌥-` (`Shift+Alt+=` / `Shift+Alt+-`) |
| Copy Path | `⇧⌘C` (`Ctrl+Shift+C`) |
| Rename (file tree) | `⇧F6` (`Shift+F6`) |
| Markdown: Toggle Bold / Italic | `⌘B` / `⌘I` (`Ctrl+B` / `Ctrl+I`) |
| Preview: Source / Split / Preview Only | `⌥⌘1` / `⌥⌘2` / `⌥⌘3` (`Shift+Alt+1` / `2` / `3`) |
| Toggle Full Screen | `⌃⌘F` (no default on Windows and Linux) |
| Quit | `⌘Q` (no default on Windows and Linux) |

In the VS Code keymap, some common shortcuts are: Go to File `⌘P` (`Ctrl+P`); Show All Commands `⇧⌘P` or `F1` (`Ctrl+Shift+P` or `F1`); Find `⌘F` (`Ctrl+F`); Replace `⌥⌘F` (`Ctrl+H`); Find in Files `⇧⌘F` (`Ctrl+Shift+F`); Replace in Files `⇧⌘H` (`Ctrl+Shift+H`); Go to Line `⌃G` (`Ctrl+G`); Go to Symbol in File `⇧⌘O` (`Ctrl+Shift+O`); Go to Definition `F12`; Show or Hide Sidebar `⌘B` (`Ctrl+B`); Focus or Hide Terminal `` ⌃` `` (`` Ctrl+` ``); Toggle Panel `⌘J` (`Ctrl+J`); Format Document `⇧⌥F` (`Shift+Alt+F`); Add Selection to Next Match `⌘D` (`Ctrl+D`).


<a id="ch-appendix-b"></a>

## Appendix B. All Commands

The table lists every command in the command palette with its default shortcut. It is generated from the command and keymap definitions of Winc. "—" means the command has no default shortcut; you can add one under Settings → Shortcuts.

| Command | macOS | Windows and Linux |
| --- | --- | --- |
| Show All Commands | ⇧⌘A | Ctrl+Shift+A |
| Go to File… | ⇧⌘O · Shift Shift | Ctrl+Shift+N · Shift Shift |
| Go to Symbol in File… | ⌘F12 | Ctrl+F12 |
| Go to Line… | ⌘L | Ctrl+G |
| Go to Definition | ⌘B | Ctrl+B |
| Go to Implementation | ⌥⌘B | Ctrl+Alt+B |
| Open Link | — | — |
| Find References | ⌥F7 | Alt+F7 |
| Back | 鼠标后退 | 鼠标后退 |
| Forward | 鼠标前进 | 鼠标前进 |
| Settings | ⌘, | Ctrl+Alt+S |
| Export Settings… | — | — |
| Import Settings… | — | — |
| Release Notes | — | — |
| Recent Notices | — | — |
| Keyboard Shortcuts | — | — |
| Record Keys | ⌥⌘K | Alt+K |
| New File | ⌘N · ⇧⌘N | Alt+Insert · Ctrl+Shift+Alt+Insert |
| New Window | — | — |
| Reload All from Disk | — | — |
| Open… | — | — |
| Open Folder… | — | — |
| Add Folder to Project… | — | — |
| Save Project As… | — | — |
| Open Project… | — | — |
| Remote: Connect to SSH Host… | — | — |
| Remote: Disconnect | — | — |
| Open Recent… | — | — |
| Open Recent File… | ⌘E | Ctrl+E |
| Save | ⌘S | Ctrl+S |
| Save Without Formatting | — | — |
| Save As… | — | — |
| Save All | — | — |
| Close Tab | ⌘W | Ctrl+F4 |
| Close Other Tabs | — | — |
| Close All Tabs | — | — |
| Reopen Closed Tab | — | — |
| Split Right | — | — |
| Split Down | — | — |
| Move to New Split Right | — | — |
| Move to New Split Below | — | — |
| Move to New Window | — | — |
| Join All Splits | — | — |
| Next Split | — | — |
| Previous Split | — | — |
| Toggle Expanded Split | — | — |
| Split Terminal | — | — |
| Terminal: Move to New Group | — | — |
| Terminal: Move to Other Panel | — | — |
| Terminal: Move to Editor Area | — | — |
| Terminal: New in Editor Area | — | — |
| Terminal: Move to Panel | — | — |
| Next Terminal Pane | — | — |
| Previous Terminal Pane | — | — |
| Next Tab | ⌃→ · ⇧⌘] | Alt+→ |
| Previous Tab | ⌃← · ⇧⌘[ | Alt+← |
| Switch to Recent Tab | ⌃Tab | Ctrl+Tab |
| Switch to Recent Tab in Reverse | ⌃⇧Tab | Ctrl+Shift+Tab |
| Close Folder | — | — |
| Close Window | — | — |
| Copy Path | ⇧⌘C | Ctrl+Shift+C |
| Copy Relative Path | — | — |
| Copy File Name | — | — |
| Copy Code Reference | ⌥⇧⌘C | Ctrl+Shift+Alt+C |
| Copy Code Reference (Absolute Path) | — | — |
| Copy Path of Current File | — | — |
| Copy Key Path | — | — |
| Open in External Terminal | — | — |
| Restart | — | — |
| Quit | ⌘Q | — |
| Undo | ⌘Z | Ctrl+Z |
| Redo | ⇧⌘Z | Ctrl+Shift+Z |
| Cut | ⌘X | Ctrl+X · Shift+Delete |
| Copy | ⌘C | Ctrl+C |
| Paste | ⌘V | Ctrl+V · Shift+Insert |
| Select All | ⌘A | Ctrl+Shift+A |
| Toggle Line Comment | ⌘/ | Ctrl+/ |
| Toggle Block Comment | ⇧⌥A | Shift+Alt+A |
| Move Cursor to Previous Paragraph | — | — |
| Move Cursor to Next Paragraph | — | — |
| Select to Previous Paragraph | — | — |
| Select to Next Paragraph | — | — |
| Markdown: Toggle Bold | ⌘B | Ctrl+B |
| Markdown: Toggle Italic | ⌘I | Ctrl+I |
| Markdown: Toggle Inline Code | ⇧⌘C | Ctrl+Shift+C |
| Markdown: Toggle Strikethrough | ⇧⌘S | Ctrl+Shift+S |
| Markdown: Toggle Highlight | — | — |
| Markdown: Paragraph | ⌘0 | Ctrl+0 |
| Markdown: Toggle Quote | ⌥⌘Q | Ctrl+Shift+Q |
| Markdown: Toggle Ordered List | ⌥⌘O | Ctrl+Shift+[ |
| Markdown: Toggle Bulleted List | ⌥⌘U | Ctrl+Shift+] |
| Markdown: Toggle Task Checkbox | ⌥⌘X | Alt+X |
| Markdown: Code Block | ⌥⌘C | Ctrl+Shift+K |
| Markdown: Math Block | ⌥⌘B | Ctrl+Shift+M |
| Markdown: Insert Table | ⌥⌘T | Ctrl+T |
| Markdown: Insert Link | ⌘K | Ctrl+K |
| Markdown: Insert Image | ⌃⌘I | Ctrl+Shift+I |
| Markdown: Toggle Focus Mode | F8 | F8 |
| LaTeX: Toggle Focus Mode | F8 | F8 |
| Markdown: Toggle Typewriter Mode | F9 | F9 |
| Markdown: Paste as Plain Text | ⌥⇧⌘V | Ctrl+Shift+Alt+V |
| Delete Line | ⌘⌫ | Ctrl+Y |
| Delete to Line Start | — | — |
| Cursor Left | ⌃B | — |
| Cursor Right | ⌃F | — |
| Cursor Up | ⌃P | — |
| Cursor Down | ⌃N | — |
| Move Cursor to Line Start | ⌃A | — |
| Move Cursor to Line End | ⌃E | — |
| Move Cursor to Start of Whole Line | — | — |
| Move Cursor to End of Whole Line | — | — |
| Delete Previous Character | — | — |
| Delete Next Character | — | — |
| Delete to Line End | — | — |
| Cut to Line End | ⌃K | — |
| Transpose Characters | — | — |
| Insert Line Break After Cursor | — | — |
| Insert Line Below | ⇧Enter | Shift+Enter |
| Insert Line Above | ⌥⌘Enter | Ctrl+Alt+Enter |
| Scroll Cursor Line to Center | ⌃L | — |
| Indent Line | — | — |
| Outdent Line | — | — |
| Move Line Up | ⌥⇧↑ | Shift+Alt+↑ |
| Move Line Down | ⌥⇧↓ | Shift+Alt+↓ |
| Copy Line Up | — | — |
| Copy Line Down | ⌘D | Ctrl+D |
| Join Lines | ⌃⇧J | Ctrl+Shift+J |
| Expand Selection | ⌥↑ | Ctrl+W |
| Shrink Selection | ⌥↓ | Ctrl+Shift+W |
| Add Cursor Above | — | — |
| Add Cursor Below | — | — |
| Add Selection to Next Match | ⌃G | Alt+J |
| Move Last Selection to Next Match | — | — |
| Select All Occurrences | ⌃⌘G | Ctrl+Shift+Alt+J |
| Keep Only Primary Cursor | Esc | Esc |
| Add Cursors to Line Ends | ⌥⇧G | Shift+Alt+G |
| Undo Cursor Change | ⌃⇧G | Shift+Alt+J |
| Redo Cursor Change | — | — |
| Column Select: Up | — | — |
| Column Select: Down | — | — |
| Column Select: Left | — | — |
| Column Select: Right | — | — |
| Go to Bracket | ⌃M | Ctrl+Shift+M |
| Transform to Uppercase | — | — |
| Transform to Lowercase | — | — |
| Transform to Title Case | — | — |
| Sort Lines Ascending | — | — |
| Sort Lines Descending | — | — |
| Trim Trailing Whitespace | — | — |
| Convert Unicode Escapes to Characters | — | — |
| Convert Characters to Unicode Escapes | — | — |
| Pretty-Print JSON | — | — |
| Minify JSON | — | — |
| Indent Using Spaces | — | — |
| Indent Using Tabs | — | — |
| Convert Indentation to Spaces | — | — |
| Convert Indentation to Tabs | — | — |
| Detect Indentation from Content | — | — |
| Change End of Line Sequence | — | — |
| Change File Language… | — | — |
| Fold | ⌘- | Ctrl+- |
| Unfold | ⌘= | Ctrl+= |
| Toggle Fold | — | — |
| Fold Recursively | ⌥⌘- | Ctrl+Alt+- |
| Unfold Recursively | ⌥⌘= | Ctrl+Alt+= |
| Fold All | ⇧⌘- | Ctrl+Shift+- |
| Unfold All | ⇧⌘= | Ctrl+Shift+= |
| Toggle Bookmark | F3 | F11 |
| Next Bookmark | — | — |
| Previous Bookmark | — | — |
| List Bookmarks | ⌘F3 | Shift+F11 |
| Clear All Bookmarks | — | — |
| Format Document | ⌥⌘L | Ctrl+Alt+L |
| Format Selection | — | — |
| Fix Problems | — | — |
| Compare with Clipboard | — | — |
| Compare with Saved Version | — | — |
| Find | ⌘F | Ctrl+F |
| Replace | ⌘R | Ctrl+R |
| Find Next | ⌘G | F3 |
| Toggle Word Highlight | ⇧⌘F7 | Ctrl+Shift+F7 |
| Clear Word Highlights | Esc | Esc |
| Find Previous | ⇧⌘G | Shift+F3 |
| Replace This Match | ⇧⌘1 | Ctrl+Shift+1 |
| Replace All | ⌥⌘Enter | Ctrl+Alt+Enter |
| Select All Find Results | ⌥Enter | Alt+Enter |
| Match Case | ⌥⌘C | Alt+C |
| Match Whole Word | ⌥⌘W | Alt+W |
| Use Regular Expression | ⌥⌘R | Alt+R |
| Show Only Matching Lines | — | — |
| Find in Files | ⇧⌘F | Ctrl+Shift+F |
| Replace in Files | ⇧⌘R | Ctrl+Shift+R |
| Find in Files (Dialog) | — | — |
| Replace All in Files | ⌥⌘Enter | Ctrl+Alt+Enter |
| Next Search Result | ⌥⌘↓ | Ctrl+Alt+↓ |
| Previous Search Result | ⌥⌘↑ | Ctrl+Alt+↑ |
| Rename… | ⇧F6 | Shift+F6 |
| Delete | Delete · ⌫ · ⌘⌫ | Delete |
| Delete Permanently | ⌥⌘⌫ | — |
| Open | Enter · F4 · ⌘↓ | Enter · F4 |
| Open (Keep Focus in File Tree) | Space | Space |
| Find in Folder… | ⇧⌘F | Ctrl+Shift+F |
| Show or Hide Sidebar | ⇧⌘F12 | Ctrl+Shift+F12 |
| Focus Sidebar | — | — |
| Show Files | ⌘1 | Alt+1 |
| Show Outline | ⌘7 | Alt+7 |
| Increase Font Size | ⌃⇧. | Shift+Alt+. |
| Decrease Font Size | ⌃⇧, | Shift+Alt+, |
| Reset Font Size | — | — |
| Zoom In | ⌃⌥= | Shift+Alt+= |
| Zoom Out | ⌃⌥- | Shift+Alt+- |
| Reset Zoom | ⌃⌥0 | Shift+Alt+0 |
| Toggle Full Screen | ⌃⌘F | — |
| Toggle Always on Top | — | — |
| Theme: Match System | — | — |
| Theme: Light | — | — |
| Theme: Dark | — | — |
| Toggle Sticky Scroll | — | — |
| Toggle Vim Mode | — | — |
| Toggle Word Wrap | — | — |
| Toggle Minimap | — | — |
| Show or Hide Line Numbers | — | — |
| Show or Hide Status Bar | — | — |
| Toggle Render Whitespace | — | — |
| Start Language Server | — | — |
| Stop Language Server | — | — |
| Restart Language Server | — | — |
| Next Problem | F2 | F2 |
| Previous Problem | ⇧F2 | Shift+F2 |
| Show Language Server Info | F1 | Ctrl+Q |
| Trigger Language Server Completion | ⌃Space | Ctrl+Space |
| Show Code Actions | ⌥Enter | Alt+Enter |
| Rename Symbol | ⇧F6 | Shift+F6 |
| Next Change | F7 | F7 |
| Previous Change | ⇧F7 | Shift+F7 |
| Copy to Left | — | — |
| Copy to Right | — | — |
| Next File | ⌃⇧→ | Shift+Alt+→ |
| Previous File | ⌃⇧← | Shift+Alt+← |
| Toggle Inline Diff | — | — |
| Git: Show Changes | ⌘0 | Alt+0 |
| Git: Show Uncommitted Changes | — | — |
| Git: Toggle Combined Diff View | — | — |
| Git: Show Diff of Selected Change | ⌘D | Ctrl+D |
| Git: Open Selected Change | F4 · ⌘↓ | F4 |
| Git: Roll Back Selected Changes | ⌥⌘Z | Ctrl+Alt+Z |
| Git: Show Log | ⌘9 | Alt+9 |
| Git: Go to Hash, Branch or Tag… | — | — |
| Git: Edit Commit Message… | F2 | F2 |
| Git: Go to Child Commit | ← | ← |
| Git: Go to Parent Commit | → | → |
| Git: Show Output | — | — |
| Git: Generate Commit Message | — | — |
| Git: Clone Repository… | — | — |
| Git: Initialize Repository | — | — |
| Git: Switch Repository | — | — |
| Git: Add Repository… | — | — |
| Git: Switch Worktree… | — | — |
| Git: New Worktree… | — | — |
| Git: Switch Branch… | — | — |
| Git: New Branch… | — | — |
| Git: Fetch | — | — |
| Git: Pull | ⌘T | Ctrl+T |
| Git: Pull with Rebase | — | — |
| Git: Pull From… | — | — |
| Git: Push | ⇧⌘K | Ctrl+Shift+K |
| Git: Push To… | — | — |
| Git: Sync | — | — |
| Git: Stash Changes… | — | — |
| Git: Stage All Changes | — | — |
| Git: Unstage All Changes | — | — |
| Git: Stage Current File | — | — |
| Git: Show History of Current File | — | — |
| Git: Compare with Branch… | — | — |
| Git: Show History for Selection | — | — |
| Git: Blame | — | — |
| Git: Commit… | ⌘K | Ctrl+K |
| Git: Roll Back Change at Cursor | ⌥⌘Z | Ctrl+Alt+Z |
| Focus or Hide Terminal | ⌥F12 | Alt+F12 |
| Terminal: Show or Hide Panel | — | — |
| Terminal: Toggle Other Panel | — | — |
| Terminal: Enable Built-in Terminal | — | — |
| Run Current Configuration | ⌃R | Shift+F10 |
| Run Current File | — | — |
| Select Python Interpreter | — | — |
| Stop Current Configuration | ⌘F2 | Ctrl+F2 |
| Edit Run Configurations | — | — |
| Send Request | — | — |
| Terminal: Clear | ⌘K | Ctrl+Shift+K |
| Terminal: Copy | ⌘C | Ctrl+C · Ctrl+Shift+C · Ctrl+Insert |
| Terminal: Paste | ⌘V | Ctrl+V · Ctrl+Shift+V · Shift+Insert |
| New Terminal | ⌘T | Ctrl+Shift+T |
| Terminal: Close Tab | ⌘W | Ctrl+Shift+W |
| Terminal: Next Tab | ⇧⌘] | Ctrl+Shift+] |
| Terminal: Previous Tab | ⇧⌘[ | Ctrl+Shift+[ |
| Terminal: Find | ⌘F | Ctrl+Shift+F |
| Terminal: Toggle Panel Position | — | — |
| Shell Command: Install winc Command | — | — |
| Shell Command: Uninstall winc Command | — | — |
| Terminal: Maximize Panel | ⇧⌘' | Ctrl+Shift+' |
| Terminal: Scroll to Top | ⌘Home | Ctrl+Shift+Home |
| Terminal: Scroll to Bottom | ⌘End | Ctrl+Shift+End |
| Terminal: Rename | — | — |
| Terminal: Previous Command | ⌘↑ | Ctrl+↑ |
| Terminal: Next Command | ⌘↓ | Ctrl+↓ |
| Terminal: Fold Command Output | ⌥⌘[ | — |
| Terminal: Unfold Command Output | ⌥⌘] | — |
| Terminal: Next Error | F2 | F2 |
| Terminal: Previous Error | ⇧F2 | Shift+F2 |
| Terminal: Run Selected Code | — | — |
| Toggle Read-Only for All Files | — | — |
| Toggle Read-Only | — | — |
| Toggle Preview | — | — |
| Show Source Only | ⌥⌘1 | Shift+Alt+1 |
| Show Source and Preview | ⌥⌘2 | Shift+Alt+2 |
| Show Preview Only | ⌥⌘3 | Shift+Alt+3 |
| Clear Recent | — | — |

<a id="ch-appendix-c"></a>

## Appendix C. All Settings

The table lists every setting by settings page. "Config key" is the name of the setting in `config.json`. Buttons and links have no config key. Some settings appear only when their module is on or on a particular platform; for example, "Explorer Context Menu" appears only on Windows. The formatting tools and language servers depend on the programs installed, so they are not listed here. See [Appendix D](#ch-appendix-d) for every key grouped by config section.

### General

**Language**

| Setting | Key | Description |
| --- | --- | --- |
| Interface Language | `language` | — |

**Launch**

| Setting | Key | Description |
| --- | --- | --- |
| Restore Last Window | `editor.restoreFolder` | Reopen the last folder or files and their tabs on launch |
| Startup View | `editor.startupView` | What launch and new windows open when nothing is restored: the start page, a new file or a new terminal |
| Remember Window Position | `editor.restoreWindow` | Open new windows at the size and position they had when last closed |

**Saving and Quitting**

| Setting | Key | Description |
| --- | --- | --- |
| Auto Save | `editor.autoSave` | Save changes when switching tabs, the terminal, or apps |
| Hot Exit | `editor.hotExit` | Quit without asking to save; restore unsaved changes on next launch |
| Confirm Before Closing | `editor.confirmClose` | Ask before closing a window or quitting Winc |
| Close Empty Windows | `editor.closeWhenEmpty` | Close a window without a folder when its last tab is closed |
| Quit with Last Window | `editor.quitOnLastWindowClose` | Quit Winc when the last window closes instead of keeping it in the Dock |

**Updates and Network**

| Setting | Key | Description |
| --- | --- | --- |
| Check for Updates Automatically | `update.autoCheck` | Check on launch and daily, and show new versions in the status bar |
| Proxy | `network.proxy` | Proxy for network requests and Git |

**Settings File**

| Setting | Key | Description |
| --- | --- | --- |
| Export Settings | — | Save settings and shortcuts to a file for another device |
| Import Settings | — | Replace settings with an exported file, backing up the current ones |


### Appearance

**Theme**

| Setting | Key | Description |
| --- | --- | --- |
| Mode | `theme` | — |
| Import VS Code color theme… | — | — |

**App Icon**

| Setting | Key | Description |
| --- | --- | --- |
| App Icon | `appIcon` | Icon style for windows, the Dock and the taskbar |

**Light Theme**

| Setting | Key | Description |
| --- | --- | --- |
| Light Theme | `lightTheme` | — |
| New Theme | — | — |

**Dark Theme**

| Setting | Key | Description |
| --- | --- | --- |
| Dark Theme | `darkTheme` | — |
| New Theme | — | — |

**Font**

| Setting | Key | Description |
| --- | --- | --- |
| Font | `ui.font` | — |
| Font Size | `ui.size` | — |
| Font Weight | `ui.fontWeight` | — |

**Interface**

| Setting | Key | Description |
| --- | --- | --- |
| Zoom | `ui.zoom` | Scale the whole window up or down |
| Status Bar | `editor.statusBar` | Show the cursor position, encoding, branch and more at the bottom |
| Animations | `ui.animations` | Animate panels, popups and list changes |
| Smooth Scrolling | `editor.smoothScrolling` | Ease mouse-wheel scrolling into place |

**Background**

| Setting | Key | Description |
| --- | --- | --- |
| Image | `ui.backgroundImage` | Show an image behind the window; uses more memory |
| Fit | `ui.backgroundFit` | How the image fills the window when their proportions differ |
| Opacity | `ui.backgroundOpacity` | Higher values make the image more visible |


### Editor

**Font and Indentation**

| Setting | Key | Description |
| --- | --- | --- |
| Font | `editor.font` | — |
| Font Size | `editor.size` | — |
| Line Height | `editor.lineHeight` | — |
| Font Weight | `editor.fontWeight` | — |
| Tab Width | `editor.tabWidth` | — |

**Display**

| Setting | Key | Description |
| --- | --- | --- |
| Line Numbers | `editor.lineNumbers` | Show line numbers, fold arrows and bookmarks beside the editor; only change marks remain when off |
| Rulers | `editor.rulers` | Show lines after the given columns, separated by commas, e.g. 80, 120 |
| Minimap | `editor.minimap` | Show a code overview beside the editor |
| Sticky Scroll | `editor.stickyScroll` | Pin the current function, class or heading to the top |
| Show Hover Cards Above | `editor.hoverAbove` | Place symbol info and problem cards above the line when they fit there |
| Color Swatches | `editor.colorDecorators` | Show a color swatch before color values |
| Unsaved Change Marks | `editor.markUnsavedChanges` | Mark unsaved edits in the gutter |
| Inline Diagnostics | `editor.inlineDiagnostics` | Show error and warning messages at the end of their lines and tint those lines |

**Text**

| Setting | Key | Description |
| --- | --- | --- |
| Word Wrap | `editor.wordWrap` | Wrap long lines at the editor width |
| Show Long Lines in Full | `editor.wholeLines` | Don’t cut off lines over 10,000 characters; the rest isn’t highlighted |
| Align CSV and TSV Columns | `editor.alignColumns` | Line up columns without changing the file |
| Ligatures | `editor.fontLigatures` | Show ->, === and similar as ligatures when the font has them |
| Italic Comments | `editor.italicComments` | Show code comments in italics |
| Whitespace | `editor.renderWhitespace` | Mark spaces and tabs with dots and arrows |
| Line Endings | `editor.renderLineEndings` | Mark line endings: ↓ LF, ↵ CRLF, ← CR |

**Brackets**

| Setting | Key | Description |
| --- | --- | --- |
| Bracket Pair Guides | `editor.bracketPairGuides` | Draw vertical lines between matching brackets at the indentation of their contents |
| Horizontal Guides | `editor.bracketPairGuidesHorizontal` | Connect guides to brackets in other columns, and mark pairs on one line |
| Highlight Active Pair | `editor.highlightActiveBracketPair` | Draw the guides of the pair containing the cursor in a stronger color |

**Cursor and Editing**

| Setting | Key | Description |
| --- | --- | --- |
| Cursor Style | `editor.cursorStyle` | In Vim mode, applies only in Insert mode |
| Blinking Cursor | `editor.cursorBlinking` | Applies to the editor and text fields |
| Smooth Cursor | `editor.smoothCaretMovement` | Slide the cursor to its new position, except block and underline cursors |
| Drag and Drop | `editor.dragAndDrop` | Drag selected text to move it; hold Ctrl (⌥ on macOS) to copy |

**Auto Pairing**

| Setting | Key | Description |
| --- | --- | --- |
| Brackets | `editor.autoPairBrackets` | Close parentheses, square brackets, and braces as you type |
| Quotes | `editor.autoPairQuotes` | Close double quotes, single quotes, and backticks as you type |
| CJK Brackets and Quotes | `editor.autoPairCjk` | Close CJK brackets and quotes as you type in Markdown |

**New Files**

| Setting | Key | Description |
| --- | --- | --- |
| Default Language | `editor.defaultLanguage` | The language of new untitled files |
| Detect Language on Paste | `editor.detectLanguageOnPaste` | Detect the language when pasting into an empty untitled file |

**Vim**

| Setting | Key | Description |
| --- | --- | --- |
| Vim Mode | `vim.enabled` | Use Vim modes and keys in the editor, previews and lists |
| Clipboard | `vim.clipboard` | When yanked or deleted text goes to the system clipboard |
| Use Find Bar | `vim.findBar` | Open the find bar with / and ?, matching plain text |
| Relative Line Numbers | `vim.relativeNumber` | Show distances from the current line on other lines |
| Highlight on Yank | `vim.yankHighlight` | Briefly highlight the text that was just yanked |


### Files

**Tabs**

| Setting | Key | Description |
| --- | --- | --- |
| Preview Tabs | `tree.previewOnClick` | Single-click opens a preview tab; double-click or edit to keep it |
| Double-Click to Close Tabs | `editor.closeTabOnDoubleClick` | Double-click a tab to close it instead of keeping a preview tab |
| Discard Changes on Tab Close | `editor.closeWithoutSaving` | Close tabs with unsaved changes without asking |
| Double-Click Tab Bar to Create File | `editor.newFileOnDoubleClick` | Double-click empty space in the tab bar to create an untitled file instead of zooming the window |
| Full File Names | `editor.fullTabNames` | Show full file names in tabs instead of shortening them |

**Opening**

| Setting | Key | Description |
| --- | --- | --- |
| Dropped Folders | `editor.dropFolder` | Whether folders dropped from the system join the project |
| Open Outside Files in New Window | `editor.openFilesInNewWindow` | Open files outside every folder in a window without one, or in a new window |
| Record Recent Folders | `editor.recordRecentFolders` | Add opened folders to the recent list |
| Record Recent Files | `editor.recordRecentFiles` | Add opened files to the recent list |

**Sidebar**

| Setting | Key | Description |
| --- | --- | --- |
| Sort Order | `tree.sortOrder` | How folders and files are ordered in the file tree; folders always stay first |
| Show File Details | `tree.showDetails` | Show the size and modified time of a file when hovering over it |
| Sticky Folders | `tree.stickyScroll` | Keep parent folders visible at the top as you scroll |
| Show Indent Guides | `tree.showIndentGuides` | Draw the vertical lines that show nesting |
| Expand Long Names on Hover | `ui.expandLongNames` | When off, a tooltip shows the full path and row buttons stay put |
| Excluded Files | `files.exclude` | Files and folders hidden from the file tree, Quick Open and Find in Files, in .gitignore syntax |
| Compact Folders | `tree.compactFolders` | Show chains of single child folders as one row |
| Auto Reveal Current File | `tree.autoReveal` | Reveal and select the current file in the file tree |
| Outline | `editor.outline` | List the current file’s functions, types and headings; click one to go to it |
| Outline Position | `editor.outlinePosition` | Below the file tree, or as a tab in the panel below or to the right of the editor |
| Find in Files | `editor.findInFiles` | Open in the sidebar or a dialog from a shortcut or the Command Palette |


### Markdown

**Font**

| Setting | Key | Description |
| --- | --- | --- |
| Font | `markdown.font` | — |
| Font Size | `markdown.size` | — |

**Preview**

| Setting | Key | Description |
| --- | --- | --- |
| Text Width | `markdown.textWidth` | Maximum text width, centered in wider previews |
| Split Preview Position | `markdown.splitPreviewPosition` | Position of the preview in split view, for every file that has one |
| Line Numbers | `markdown.lineNumbers` | Show source line numbers beside the preview |
| Strict Line Breaks | `markdown.strictLineBreaks` | Join single line breaks in paragraphs and list items; end a line with two spaces or a backslash to break it |
| Outline | `markdown.outline` | Show heading navigation beside the preview; hover to expand, click to jump |
| Drag Handles | `markdown.drag` | Show handles beside blocks and list items to reorder them or insert blocks above or below |
| Remote Images | `markdown.remoteImages` | Show remote images; when off, show alt text |

**Writing**

| Setting | Key | Description |
| --- | --- | --- |
| Writing Shortcuts | `markdown.shortcuts` | Use writing shortcuts in Markdown source too |
| Focus Mode | `markdown.focusMode` | Fade all but the current paragraph while editing Markdown |
| Typewriter Mode | `markdown.typewriterMode` | Keep the current line centered while editing Markdown |
| Formatting Toolbar | `markdown.selectionToolbar` | Show formatting buttons after selecting text |

**Pasted Images**

| Setting | Key | Description |
| --- | --- | --- |
| Folder | `markdown.imageFolder` | Relative to the Markdown file’s folder; ${filename} is the file name |
| File Name | `markdown.imageName` | Without extension; ${filename} is the file name, ${date} the paste time |

**LaTeX**

| Setting | Key | Description |
| --- | --- | --- |
| LaTeX Program | `latex.path` | Program that compiles LaTeX; found automatically when empty |
| Focus Mode | `latex.focusMode` | Fade all but the current paragraph while editing LaTeX |


### Formatting

**On Save**

| Setting | Key | Description |
| --- | --- | --- |
| Trim Trailing Whitespace | `files.trimTrailingWhitespace` | Remove spaces and tabs at line ends before saving, except in Markdown; .editorconfig takes precedence |
| Insert Final Newline | `files.insertFinalNewline` | End files with a line break before saving; .editorconfig takes precedence |
| Format | `format.onSave` | Format files with the chosen formatter before saving |
| Fix Problems | `format.fixOnSave` | Fix lint problems that can be fixed before saving |
| Excluded Languages | `format.onSaveExclude` | Skip fixing and formatting files in these languages on save |

**Formatters**

| Setting | Key | Description |
| --- | --- | --- |
| Format Commands | `format.commands` | The formatting command for each language, such as `"rust": "rustfmt --edition 2021"`. Empty means automatic; `false` turns it off |

**Fixers**

| Setting | Key | Description |
| --- | --- | --- |
| Fix Commands | `format.fixCommands` | The command that fixes problems on save for each language, written the same way as Format Commands |


### Language Servers

| Setting | Key | Description |
| --- | --- | --- |
| Start Language Servers for All Projects | `lsp.autoStart` | Start the language servers found for a project without asking; servers may run code from the project |
| Inlay Hints | `lsp.inlayHints` | Show types, parameter names, and other hints from the server in the code without changing the file |

**Servers**

| Setting | Key | Description |
| --- | --- | --- |
| Server Commands | `lsp.commands` | The language server commands for each language. The first is the primary server; `false` or an empty array turns servers off |


### Git

**General**

| Setting | Key | Description |
| --- | --- | --- |
| Git Program | `git.path` | Found on PATH when empty |
| Open Worktrees In | `git.openWorktree` | Open worktrees in a new window or the current one |
| Log Position | `git.logPlacement` | Open the log in the Git panel or the editor area |
| Repository Search Depth | `git.repositoryScanDepth` | Folder levels searched for Git repositories, including nested ones |
| Confirm Before Committing All | `git.confirmCommitAll` | When nothing is staged, ask before staging all changes |
| Trust All Repositories | `git.trustAllRepositories` | Run credential helpers, hooks and other programs set in repository configuration without asking |

**Commit**

| Setting | Key | Description |
| --- | --- | --- |
| Staging Area Layout | `git.stagingArea` | Group changes into staged and unstaged; when off, select with checkboxes |
| Show Changes as Tree | — | Group changes by folder |
| Line Counts | `git.lineCounts` | Show the lines added and removed beside each file and group |
| Commit History | `git.commitHistory` | List recent commits and their graph below the changes |

**Diff and Blame**

| Setting | Key | Description |
| --- | --- | --- |
| Combined Diff View | `git.combinedDiff` | Selecting a file reveals it in Uncommitted Changes, not in a separate diff |
| Inline Diff | `editor.diffInline` | Stack old and new content; when off, show them side by side |
| Collapse Unchanged Regions | `editor.diffCollapseUnchanged` | Fold long unchanged stretches to one line |
| Current Line Blame | `git.inlineBlame` | Show the author, time and message of the last change on the cursor line |

**Remote**

| Setting | Key | Description |
| --- | --- | --- |
| Pull Method | `git.pull` | Merge or rebase upstream commits when pulling and syncing |
| Confirm Before Pushing | `git.confirmPush` | List the target repository and outgoing commits before pushing |
| Remember Passwords | `git.rememberCredentials` | Save HTTPS passwords and SSH key passphrases in the system keychain; turning this off removes them |
| Auto Fetch | `git.autoFetch` | Fetch from remotes in the background every 3 minutes |


### Terminal

**Shell**

| Setting | Key | Description |
| --- | --- | --- |
| Default Shell | `terminal.shell` | Shell for new terminals; quote paths that contain spaces |
| Start Folder | `terminal.startFolder` | Where new terminals start when no folder is open |
| Winc Prompt | `terminal.prompt` | Replace the default prompt with the folder, Git branch and exit status |
| Shell Integration | `terminal.shellIntegration` | Group output by command and load Python environments automatically |
| Mark Command Errors | `terminal.markErrors` | Mark the code lines that the output of a failed command points to |
| Edit Commit Messages in Winc | `terminal.gitEditor` | Open them in a tab when git asks, and continue once it closes; for new terminals |

**Font**

| Setting | Key | Description |
| --- | --- | --- |
| Font | `terminal.font` | — |
| Font Size | `terminal.size` | — |
| Font Weight | `terminal.fontWeight` | — |

**Cursor**

| Setting | Key | Description |
| --- | --- | --- |
| Cursor Style | `terminal.cursorStyle` | Default shape when a program doesn’t choose one |
| Blinking Cursor | `terminal.cursorBlinking` | Programs that set their own cursor keep their choice |

**Panel**

| Setting | Key | Description |
| --- | --- | --- |
| Panel Position | `terminal.position` | — |
| Tab Position | `terminal.verticalTabs` | — |

**Behavior**

| Setting | Key | Description |
| --- | --- | --- |
| Copy on Select | `terminal.copyOnSelect` | Copy selected text to the clipboard automatically |
| Right Click | `terminal.rightClick` | Copy or Paste copies the selection, or pastes if none; hold Alt (⌥) for the menu |
| Confirm Before Closing | `terminal.confirmClose` | Ask before closing a tab that’s still running a program |
| Restore Previous Output | `terminal.restoreOutput` | Show each terminal’s recent output when a folder reopens; saved on this computer |
| Terminal Application Priority | `terminal.applicationPriority` | Send shortcuts to the terminal program, except terminal management, copy and paste |
| Meta Key | `terminal.optionAsMeta` | Send an Esc prefix instead of typing special characters with the chosen ⌥ |


### Remote

**Sign-In**

| Setting | Key | Description |
| --- | --- | --- |
| Remember SSH Passwords | `remote.rememberPasswords` | Save login passwords for remote hosts in the system keychain; turning this off removes them |
| Git Identity | `remote.gitIdentity` | Use this machine's Git name and email for commits on hosts that have none |
| Host Settings | `remote.hosts` | Settings for each SSH host: language servers, formatters, shell, environment and server folder |
| Default Server Directory | `remote.serverDir` | Default server directory for all remote hosts, set before connecting; empty uses `~/.winc-server` |
| Default Environment Variables | `remote.env` | Default environment variables for all remote hosts, merged with each host's own variables |


### AI

**Features**

| Setting | Key | Description |
| --- | --- | --- |
| Generate Commit Messages | `git.generateCommitMessage` | Generate commit messages with the model in the commit view |
| Commit Message Prompt | — | A custom prompt replaces the built-in one entirely |

**API**

| Setting | Key | Description |
| --- | --- | --- |
| Service URL | `ai.baseUrl` | Endpoint of the model service, including the version path |
| API Key | `ai.apiKey` | Stored in the local config file |
| API Protocol | `ai.protocol` | Interface format of requests and responses |
| Model | `ai.model` | Model name specified in each request |
| Timeout | `ai.timeout` | Maximum time to wait for the model to respond, in seconds |
| Verify Certificate | `ai.verifyCertificate` | Turn off only for a trusted service with a self-signed certificate |

**Request Headers**

| Setting | Key | Description |
| --- | --- | --- |
| Add Header… | — | — |


### Modules

**Modules**

| Setting | Key | Description |
| --- | --- | --- |
| Git | `git.enabled` | File status, branches, commits, the log and other Git features |
| Terminal | `terminal.enabled` | Terminal panel and editor terminals (⌥F12); starts a helper process when used |
| SSH Remote | `remote.enabled` | Open remote folders over SSH; runs a server process on the host |
| Language Servers | `lsp.enabled` | Diagnostics, completion, go to definition, renaming, and more; starts installed language servers when used (experimental) |
| Plugins | `plugins.enabled` | Themes, file types, tools and commands from plugins (experimental) |


### Shortcuts


### About

| Setting | Key | Description |
| --- | --- | --- |
| Version | — | — |

**Updates**

| Setting | Key | Description |
| --- | --- | --- |
| Software Update | — | In-app updates aren’t available in this build |

**Links**

| Setting | Key | Description |
| --- | --- | --- |
| Release Notes | — | — |
| Website | — | — |
| GitHub | — | — |
| Telegram | — | — |
| Discord | — | — |
| Sponsor | — | — |
| License | — | — |

<a id="ch-appendix-d"></a>

## Appendix D. config.json

Winc stores both user settings and project settings in `config.json`. The file is read as JSONC: `//` and `/* */` comments and trailing commas are allowed. Write only the entries you want to change; the rest use their defaults. See [Appendix C](#ch-appendix-c) for the name and description of each setting on its settings page.

### File locations

- **User config.** Stores every setting for the current user:
  - macOS: `~/Library/Application Support/winc/config.json`
  - Windows: `%APPDATA%\winc\config.json` (the portable version stores it in a `data` folder next to `winc.exe`)
  - Linux: `~/.config/winc/config.json` (if `XDG_CONFIG_HOME` is set, the `winc` folder inside it is used)
- **Project config.** Stored in `.winc/config.json` in each folder of the project (the opened folder and added folders), and can be committed to the repository and shared with others. A remote folder's file is read on the remote host. Project configs accept only some sections and keys; see [Project config](#s-appendix-d-project).

The user config must be UTF-8 (a BOM is allowed). On Linux and macOS, saving, saving as or writing the user config with Vim from the editor sets its permissions to be readable only by the current user (`0600`).

### Sections and keys of the user config

The top level is an object made of the sections in the table below (objects) and the top-level single-value settings. Values have the same types as the settings: switches are `true` / `false`, numbers are JSON numbers, lists are arrays and maps are objects.

| Section | Contents | Keys in the section |
| --- | --- | --- |
| `editor` | Editor, tabs, opening files, diagnostics, diffs | `font`、`size`、`lineHeight`、`fontWeight`、`fontLigatures`、`italicComments`、`wheelZoom`、`httpResponseBeside`、`rulers`、`tabWidth`、`maxTabs`、`autoSave`、`hotExit`、`closeWithoutSaving`、`confirmClose`、`quitOnLastWindowClose`、`closeWhenEmpty`、`restoreFolder`、`startupView`、`recordRecentFolders`、`recordRecentFiles`、`defaultLanguage`、`extensionLanguages`、`detectLanguageOnPaste`、`openFolderInNewWindow`、`openFilesInNewWindow`、`dropFolder`、`findInFiles`、`stickyScroll`、`dragAndDrop`、`autoPairBrackets`、`autoPairQuotes`、`autoPairCjk`、`wordWrap`、`alignColumns`、`wholeLines`、`minimap`、`markUnsavedChanges`、`renderLineEndings`、`renderControlCharacters`、`inlineDiagnostics`、`hoverAbove`、`colorDecorators`、`bracketPairColorization`、`wordSeparators`、`bracketPairGuides`、`bracketPairGuidesHorizontal`、`highlightActiveBracketPair`、`smoothScrolling`、`smoothCaretMovement`、`outline`、`outlinePosition`、`renderWhitespace`、`cursorStyle`、`cursorBlinking`、`diffInline`、`diffCollapseUnchanged`、`diffIndentHeuristic`、`lineNumbers`、`statusBar`、`fullTabNames`、`closeTabOnDoubleClick`、`newFileOnDoubleClick`、`restoreWindow` |
| `ui` | Interface font, zoom, background and title bar | `font`、`animations`、`expandLongNames`、`size`、`zoom`、`fontWeight`、`backgroundImage`、`backgroundOpacity`、`backgroundFit`、`titleBarStyle` |
| `tree` | File tree | `confirmDragAndDrop`、`compactFolders`、`previewOnClick`、`autoReveal`、`showDetails`、`stickyScroll`、`showIndentGuides`、`copyPathSeparator`、`copyRelativePathSeparator`、`sortOrder` |
| `markdown` | Markdown preview and writing | `splitPreviewPosition`、`remoteImages`、`font`、`size`、`lineNumbers`、`strictLineBreaks`、`frontVertical`、`outline`、`numberHeadings`、`drag`、`shortcuts`、`focusMode`、`typewriterMode`、`selectionToolbar`、`imageFolder`、`imageName`、`textWidth`、`fitTablesToTextWidth` |
| `latex` | LaTeX | `path`、`focusMode` |
| `update` | Updates | `autoCheck` |
| `terminal` | Terminal | `external`、`enabled`、`font`、`size`、`fontWeight`、`cursorStyle`、`cursorBlinking`、`shell`、`startFolder`、`shellIntegration`、`markErrors`、`confirmClose`、`restoreOutput`、`prompt`、`gitEditor`、`copyOnSelect`、`rightClick`、`boldIsBright`、`verticalTabs`、`applicationPriority`、`position`、`scrollback`、`minimumContrast`、`optionAsMeta` |
| `vim` | Vim mode | `enabled`、`clipboard`、`findBar`、`ignoreCase`、`smartCase`、`scrollOff`、`handleKeys`、`relativeNumber`、`yankHighlight`、`timeoutLen`、`leader`、`keys` |
| `git` | Git | `enabled`、`confirmPush`、`rememberCredentials`、`trustAllRepositories`、`inlineBlame`、`commitHistory`、`lineCounts`、`autoFetch`、`logAllBranches`、`forges`、`stagingArea`、`confirmCommitAll`、`combinedDiff`、`generateCommitMessage`、`repositoryScanDepth`、`path`、`worktreeRoot`、`openWorktree`、`pull`、`logPlacement`、`worktreeCopy` |
| `ai` | Model for commit messages | `baseUrl`、`apiKey`、`verifyCertificate`、`protocol`、`model`、`reasoningEffort`、`timeout`、`headers` |
| `network` | Network proxy | `systemProxy`、`proxy` |
| `remote` | Remote hosts | `enabled`、`rememberPasswords`、`localFolders`、`gitIdentity`、`serverDir`、`env`、`hosts` |
| `keyboard` | Keymap and custom shortcuts | `keymap`、`shortcuts` |
| `format` | Formatting and fixing | `onSave`、`onSaveExclude`、`commands`、`fixOnSave`、`fixCommands` |
| `files` | Tidying files on save and exclude patterns | `trimTrailingWhitespace`、`insertFinalNewline`、`exclude` |
| `lsp` | Language servers | `enabled`、`autoStart`、`inlayHints`、`commands`、`servers` |
| `plugins` | Plugins | `enabled`、`active`、`settings`、`dev`、`checkUpdates` |

Top-level single-value settings:

| Key | Values | Description |
| --- | --- | --- |
| `theme` | `"auto"`, `"light"`, `"dark"` | Light or dark mode; `auto` follows the system |
| `appIcon` | `"graphite-blue"` (default), `"graphite-orange"`, `"blue"`, `"blue-teal"`, `"white-blue"`, `"white-orange"`, `"white-blue-dot"`, `"white-teal"` | App icon style |
| `lightTheme`, `darkTheme` | Theme name | Theme used in light and dark mode |
| `language` | `"auto"`, `"zh-CN"`, `"en-US"` | Interface language; `auto` follows the system |

### Special formats

**Formatting and fixing commands**

In `format.commands` and `format.fixCommands`, the key is a language (id or display name such as `json` or `JSON`, case-insensitive) and the value is a command string. `false` turns off tools for that language; an empty string is the same as leaving it out.

```json
{
  "format": {
    "onSave": true,
    "onSaveExclude": ["markdown"],
    "commands": {
      "rust": "rustfmt --edition 2021"
    }
  }
}
```

**Language servers**

In `lsp.commands`, the key is a language and the value is a command string, a command object, or an array of them. A command object has `command`, `args` and `env`. In an array, the first entry is the primary server and the others run alongside it. `false` or an empty array turns off servers for that language. In `lsp.servers`, the key is a server program name and each entry can set `settings` (object), `initializationOptions` (any JSON) and `env` (object); the user config accepts all three.

```json
{
  "lsp": {
    "commands": {
      "python": "pyright-langserver --stdio",
      "rust": [
        { "command": "rust-analyzer", "env": { "RA_LOG": "info" } }
      ],
      "vue": [
        "vue-language-server --stdio",
        "typescript-language-server --stdio"
      ]
    },
    "servers": {
      "gopls": {
        "settings": { "gopls": { "staticcheck": true } },
        "initializationOptions": { "usePlaceholders": true }
      }
    }
  }
}
```

**Keymap and shortcuts**

`keyboard.keymap` can be `"idea"`, `"vscode"` or `"eclipse"`. `keyboard.shortcuts` maps a command name to an array of key strings; the whole array replaces the default keys of that command. A command name is the lowercase id of a command (such as `paste`), or a plugin target `<plugin-id>.<command-id>`, `snippet:<plugin-id>.<snippet-name>` or `dialog:<plugin-id>.<dialog-id>`. To record key names, use the shortcut editor under Settings → Shortcuts.

```json
{
  "keyboard": {
    "keymap": "vscode",
    "shortcuts": {
      "paste": ["ctrl+alt+v"]
    }
  }
}
```

**Remote hosts**

`remote.serverDir` and `remote.env` are the default server directory and default environment variables for all remote hosts; values set for one host in `remote.hosts` take priority. `remote.env` is merged with a host's `env`, where the host's value wins for the same name. Each host in `remote.hosts` can set `shell`, `serverDir`, `env`, `lspCommands`, `formatCommands` and `forwardPorts`. `remote.localFolders` maps a remote folder (key written as `host:/path`) to a local folder.

```json
{
  "remote": {
    "serverDir": "~/.local/share/winc-server",
    "env": { "HTTP_PROXY": "http://proxy:7890" },
    "hosts": {
      "me@build": {
        "shell": "/bin/zsh",
        "serverDir": "~/winc-server"
      }
    }
  }
}
```

**Plugins**

`plugins.enabled` turns on the Plugins module, `plugins.active` enables or disables plugins by plugin id, `plugins.settings` holds global plugin settings by plugin id, `plugins.dev` lists absolute paths of development plugins, and `plugins.checkUpdates` controls daily update checks for plugins installed from Git.

```json
{
  "plugins": {
    "enabled": true,
    "active": { "winc.python": true },
    "settings": { "example.plugin": { "option": true } }
  }
}
```

<a id="s-appendix-d-project"></a>

### Project config

`.winc/config.json` accepts only the sections and keys in the table below. Other sections, other keys and keys that belong only in the user config are ignored and reported as config problems. When the same setting appears in both the project config and the user config, the project config wins.

| Section | Allowed keys | Description |
| --- | --- | --- |
| `format` | `onSave`, `onSaveExclude`, `fixOnSave` | Format and fix on save, and excluded languages |
| `files` | `trimTrailingWhitespace`, `insertFinalNewline`, `exclude` | Trim trailing whitespace and add a final newline on save, and exclude patterns |
| `plugins` | `active` | Enable plugins for this folder by plugin id |
| `lsp` | `settings` and `initializationOptions` under `servers`; `select` | Server options, and choosing a server for a language |

- Exclusion rules in `format` and `files` apply together with user settings: a language excluded on either side is not formatted or fixed, and `files.exclude` patterns are added after the user patterns.
- If a project turns on `format.onSave` or `format.fixOnSave` while the user config has not, the first save asks for confirmation. `format.commands` and `format.fixCommands` belong in the user config only; a project cannot choose the programs.
- Under `lsp.servers.<server>`, `command`, `args` and `env` are not allowed; when `settings` or `initializationOptions` change, Winc asks again before the server next starts.
- `plugins.active` only enables plugins for this folder. A project that asks to turn on a plugin still asks you first; plugins that are not installed or approved do not run.
- In `lsp.select`, the key is a language (id or display name) and the value is a server program name or `"environment"`. For a program name, Winc first looks among the commands you configured for that language, then in the built-in server table when no command is configured; if nothing matches, it uses the default server and shows one notice in the status bar. For `"environment"`, Winc looks for a built-in server in local folders of the project such as `.venv/bin`, `venv/bin` and `node_modules/.bin`; remote and WSL projects keep the default search. A server chosen by a project counts as coming from the project and asks for confirmation before its first start; a project cannot use it to supply a new program path, arguments or environment variables.

For example, the following project config turns on format on save, adds an exclude pattern, enables a plugin and chooses servers for Python and Rust:

```json
{
  "format": {
    "onSave": true,
    "onSaveExclude": ["markdown"]
  },
  "files": {
    "exclude": ["dist/**"]
  },
  "plugins": {
    "active": { "winc.python": true }
  },
  "lsp": {
    "servers": {
      "gopls": {
        "settings": { "gopls": { "staticcheck": true } },
        "initializationOptions": { "usePlaceholders": true }
      }
    },
    "select": {
      "python": "environment",
      "rust": "rust-analyzer"
    }
  }
}
```

### Reading, validation and saving

- Opening and saving `config.json` in Winc applies the changes immediately. Project configs are read again when saved, and run configs when the configuration menu is opened or before running.
- When a config has problems, startup shows the file, line, column and key in every window, with Open to jump to the place and Show All Problems to list them all; opening `config.json`, `.winc/config.json` or `.winc/run.json` also shows diagnostics on the affected lines. Unknown keys suggest the closest key or language; values under `apiKey`, `proxy`, `headers`, `env` and `settings` are not shown in notices.
- Changing settings in the settings pages rewrites only the entries that changed; untouched entries, values ignored when reading and unknown keys are preserved. If the old file cannot be parsed or contains comments, Winc first saves it as `config.json.bak` and then writes the file without comments, telling you where the backup is. Editing and saving `config.json` in the editor does not go through this step.
- The user config accepts UTF-8 only (including UTF-8 with a BOM). On Linux and macOS, saving, saving as or writing the user config with Vim from the editor sets its permissions to be readable only by the current user (`0600`).

<a id="ch-appendix-e"></a>

## Appendix E. run.json

`.winc/run.json` stores a folder's common run commands. Each workspace folder (the opened folder and added folders) has its own file; it can be committed to the repository. A remote folder's file is read on the remote host and its commands run there. The file is read as JSONC: `//` and `/* */` comments and trailing commas are allowed.

```json
{
  "configurations": [
    {
      "name": "dev",
      "command": "npm",
      "args": ["run", "dev"],
      "cwd": ".",
      "env": { "NODE_ENV": "development" }
    }
  ]
}
```

The root object has only one key, `configurations`, whose value is an array of configuration objects.

| Field | Required | Type | Description |
| --- | --- | --- | --- |
| `name` | Yes | String | Configuration name. Names must be unique in the file; a later duplicate is ignored. |
| `command` | Yes | String | The command, run by the shell. As when typed in the terminal, aliases, pipes and `PATH` apply. |
| `args` | No | Array of strings | Arguments appended after the command, each quoted for the current shell; no arguments when omitted. |
| `cwd` | No | String | Working directory. A relative path is relative to the folder the configuration belongs to; omit it or write `"."` for that folder. |
| `env` | No | Object | Extra environment variables; keys and values are strings. A variable name cannot be empty or contain `=` or a NUL character. |

**Validation**

- If the file is not valid JSON, or its root is not an object, no configuration is loaded and the reason is shown.
- `configurations` must be an array. When an item is invalid (not an object, missing a non-empty `name` or `command`, wrong field type, and so on), only that item is skipped and its reason is shown; the other configurations still work.
- Unknown keys and invalid environment variable names are reported and ignored; a duplicate name keeps the earlier entry.

**Detected commands**

Without a `.winc/run.json` in a folder, Winc detects common commands from that folder's project files and writes nothing to the project. Supported project files include `package.json`, `deno.json`, `Cargo.toml`, `go.mod`, `pyproject.toml`, `pom.xml`, Gradle, `Gemfile`, `composer.json`, `Package.swift`, `CMakeLists.txt`, `Makefile` and `justfile`. Each source lists at most 6 commands and there are at most 12 in total; common scripts such as `dev`, `start`, `serve`, `run`, `build`, `test` and `lint` come first. Winc lists only commands it has evidence for and does not check whether the tool is installed.

Edit Run Configurations opens the folder's `.winc/run.json`. When the file does not exist, Winc creates one for the project type with the detected commands and every field (or one example command when nothing is detected), and never changes an existing file.

**Running, terminal tabs and confirmation**

- The right side of the terminal tab bar has the run configuration menu, Run and Stop buttons. Run Current Configuration has the default shortcut `⌃R` (`Shift+F10` on Windows and Linux); Stop Current Configuration is `⌘F2` (`Ctrl+F2` on Windows and Linux).
- Each configuration has at most one terminal tab: running it again replaces the tab of that configuration. After the program exits the tab stays so you can read its output; run configuration tabs are not restored when a window is reopened.
- When several folders have configurations, the opened folder's configurations come first and added folders follow; in the menu a configuration name is prefixed with its folder name (for example `repo-b · dev`).
- When you switch to a terminal tab started by a run configuration, the menu and the Run and Stop buttons select that tab's configuration automatically; ordinary shell tabs, install or plugin task tabs, and configurations removed or renamed keep the current selection.
- Before a configuration runs for the first time, Winc shows its command, arguments, working directory and environment variables and asks for confirmation; it asks again when the command, arguments, working directory or environment variables change. Confirmations are recorded per folder and configuration name. Configurations come from the project repository, so run only ones you trust. See [Section 10.7](#s-10-7).
- Run configurations, detected project commands, install tasks and plugin commands all appear in the same configuration menu; this appendix describes only `.winc/run.json`.