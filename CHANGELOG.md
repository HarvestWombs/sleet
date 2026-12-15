# Changelog

What changed in each Sleet release. Each release's notes on GitHub come from
its section here, so add one before tagging (the release build stops if the
version has no section).

## [Unreleased]

## [0.1.7] - 2026-12-14

### Changed

- Keyboard shortcuts in Settings are sorted under Tabs, Page, Bookmarks and
  Sleet headings.
- Settings keeps room for the scrollbar on every page, so it no longer shifts
  sideways between short and long pages.

### Fixed

- Signing in with Google and other sign-in popups work: popups that ask for a
  window size, or start blank, open as real popup windows linked to the page
  that opened them, instead of a tab stuck on about:blank.
- The search box on the first Home tab no longer loses focus after a letter or
  two (the suggestions list took the keyboard the first time it appeared).

## [0.1.6] - 2026-11-30

### Changed

- Tabs marked **Keep tab active** load in the background when Sleet starts,
  so they're ready (and keep running) without being picked first.
- Sleet checks for a new version shortly after it starts and every 6 hours,
  and shows a notice with **Install and restart** when one is out. **Later**
  skips that version. Turn it off in Settings › Advanced.

## [0.1.5] - 2026-11-30

### Fixed

- A tab closed right after it opened (a sign-in popup, say) could leave
  its page stuck on screen over whichever tab you picked next.

## [0.1.4] - 2026-11-28

### Changed

- **Ctrl+number switches tabs** again (number row or numpad). Type more
  digits for tab 10 and up: Ctrl+1, 2 goes straight to tab 12. Releasing Ctrl
  picks at once; while Ctrl stays held, Sleet waits a moment for another digit
  (Settings › Keyboard shortcuts › Wait for another tab digit). The tab it's
  about to pick is outlined, and the tab list scrolls to the tab you switch to.
- **Alt+number opens pinned sites** (Alt+9 the last).
- Pinned sites now open a new tab each time by default. Turn on **Single
  instance** (right-click a pinned site) to go back to its one tab instead;
  those show a small "1".

### Fixed

- Drag and drop on sites works: dragging items within a page (like songs
  into Suno's audio section) and dropping files from your computer. The
  app's own drop handler used to take the drops before the page saw them.
- The first arrow key press in the address suggestions now moves the
  highlight (it used to land on the row already highlighted).
- Linux builds no longer warn about Windows-only code.
- Popups Sleet draws over pages (suggestions, notices, site info…) now give
  their memory back after a minute unused, about 35 MB each. The tooltip and
  context menu stay ready. In other windows than the first, rarely used ones
  were never closed at all.

## [0.1.3] - 2026-11-27

### Added

- **Bookmarks on the Home page**, laid out on one grid like the Windows 10
  Start screen. Bookmarks can sit on their own or in groups.
  - Drag a tile anywhere on the grid, into a group, or into a group's
    gutter (the column right of it and the row under it) to make the group
    bigger. The gutter lights up while you drag.
  - Make groups with **New group** (top left of the Home page) or by
    right-clicking empty grid. Drag a group by its name to move it, and drag
    its edge or corner to resize it. Neighbors move out of the way.
  - Each group has a ⋮ menu for its name, a color (swatches or a custom
    color), opening all its bookmarks, and removing it with or without its
    bookmarks. Double-click a group's name strip to rename it.
  - Site icons are fetched for bookmarks whose sites aren't open.
- **Customize** on the Home page: greeting and clock, keyboard hints,
  bookmarks, names under tiles, tile size, and how much groups are tinted.
- The bookmark button in the address bar adds the page to the Home page
  (Ctrl+D). The star pins it to the sidebar.
- **Alt+D** lists every bookmark in the address bar; typing narrows it.
- The sidebar's grid is now **Pinned** sites. Ctrl+1–9 open them in order
  (Ctrl+9 the last). A pinned site can be set to open a new tab every time
  (right-click › New tab every time).
- **Keyboard shortcuts** can be changed in Settings › Keyboard shortcuts.
  More actions have Alt shortcuts, and they work while a web page has focus.
- Sleet's own icon replaces the "S" on the Home page.

### Changed

- Clicking a finished download's notice opens the file; its button opens the
  Downloads page.
- The ⋯ button in the toolbar is gone; the command palette is still Ctrl+K.

### Fixed

- The address suggestions could shrink to a sliver when the list was long.

## [0.1.2] - 2026-11-27

### Added

- **Keep tab active**: a tab menu item that stops a tab from being unloaded
  to save memory. Kept tabs show an anchor in the sidebar.

### Fixed

- Logging in no longer shows the engine's own "save password" prompt and
  suggestion list on top of Sleet's password popup.

## [0.1.1] - 2026-11-25

### Fixed

- Clicking a link in another app while Sleet was open could start a second
  Sleet that crashed. Links now always open as a tab in the window you used
  last.
- When Sleet is the default browser, it keeps Windows pointing links at the
  installed copy, even after an update or reinstall.

## [0.1.0] - 2026-11-25

First release.

- Vertical tabs, tab groups, bookmarks with folders and import from other
  browsers, and tabs that sleep to save memory.
- Docking: tabs side by side, each pane with its own title bar.
- Multiple windows, with tabs that move between them without reloading.
- Downloads with pause and resume, Save as, and "always open" file types.
- Tracking prevention, a popup blocker, HTTPS upgrades, private tabs and
  per-site permissions.
- A built-in password manager (Argon2id and XChaCha20-Poly1305).
- Find in page, print and save as PDF, full-screen video, crash recovery and
  signed in-app updates.

[0.1.7]: https://github.com/HarvestWombs/sleet/releases/tag/v0.1.7
[0.1.6]: https://github.com/HarvestWombs/sleet/releases/tag/v0.1.6
[0.1.5]: https://github.com/HarvestWombs/sleet/releases/tag/v0.1.5
[0.1.4]: https://github.com/HarvestWombs/sleet/releases/tag/v0.1.4
[0.1.3]: https://github.com/HarvestWombs/sleet/releases/tag/v0.1.3
[0.1.2]: https://github.com/HarvestWombs/sleet/releases/tag/v0.1.2
[0.1.1]: https://github.com/HarvestWombs/sleet/releases/tag/v0.1.1
[0.1.0]: https://github.com/HarvestWombs/sleet/releases/tag/v0.1.0
