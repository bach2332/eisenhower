# Priority Matrix

A static web app (plain HTML/JS, no build step) that you can install as a PWA on Android. Tasks are stored on the device and synced through a private GitHub Gist.

## Features

- **Pin to top**: tick *📌 Pin to top* when adding or editing a task and it stays above the other tasks in its list, in every view. Pinned tasks show a 📌.
- **Quick note**: the 📝 Note button opens a meeting/call template (topic, who, main points, decided, to-do, questions, extra). Save it (synced through the Gist like tasks), reopen it from *Saved notes*, or **Copy text** to paste into Teams as plain text.
- **Three views**: **Matrix** (overview), **List** (one column grouped by board, full titles, deadline and tags — best on phones) and **Table**.
- **Status in words**: in the compact Matrix, late and due-soon tasks carry a text chip (Late 2d, Today, Tomorrow) instead of colour only.
- **Filters**: the Table has a single Filters button (with a count) that opens a sheet for Show / Board / Tag / Group / Sort.
- **Settings in three tabs**: Sync, Preferences, Data. Header icons have text labels.
- **Quick add** is short: title, board, deadline and type; Detail, Tags and Repeat sit under **More options**.
- **Backlog**: where unsorted tasks live. New tasks land here first.
- **Four quadrants**: **Now** (urgent + important), **Next** (important, not urgent), **Hand off** (urgent, less important), **Maybe** (not urgent, less important).
- **Quick add**: tap `+`, type a title, press Enter. Optionally add a detail, pick the target quadrant and set a deadline (Today / Tomorrow / +1 week) right away.
- **Deadline + timeline**: each task shows `start date → deadline`, a time-elapsed bar and a plain label (Due today, 3 days left, 2 days overdue, ...). Orange when the deadline is close, red when overdue. The start date defaults to the creation date and can be changed in the Edit sheet.
- **Detail**: optional description (up to 2000 characters); the card shows an icon and a one-line preview.
- **Move and reorder**: hold the ⠿ handle for half a second, then drag. Drop into another quadrant, or between cards to put a task exactly where you want it. You can also tap a task and choose a quadrant in the Edit sheet.
- **Order inside a quadrant** (and Backlog): tasks with a deadline come first, nearest deadline on top. Tasks without a deadline sit below them and can be sorted by hand.
- **Complete**: tap the circle on the left (with Undo). The completion date and the quadrant the task was in are kept ("Done 09/11 · from Now").
- **Two views**: Matrix and Table (filter, sort, search, Deadline and Done columns).
- **Tags**: create coloured tags with the tag button in the header (rename, recolour, delete), pick any number per task when adding or editing. Cards show the tag pills (a coloured left edge on phones); Table adds a Tags column, a tag filter, search by tag name, and **Group by tag**. Tags sync through the Gist with the tasks.
- **Clear done** asks for confirmation: type `delete` to unlock the button (undo is offered right after). Repeating tasks in Done are kept.
- **Duplicate check**: while you type a new task's title, similar existing tasks (title, detail or tag match; accents ignored, done tasks included) appear under the box. Tap one to open it (Back returns to your draft). If an open task has exactly the same title, the first Add only warns; tap Add again to create it anyway.
- **Unsaved-changes guard**: in the Edit screen, tapping outside / Esc / ✕ closes it right away when nothing was changed. After any change it stays open and asks “Save your changes?” (Save / Discard / Keep editing); change it back and it closes freely again.
- **Edit history**: every task keeps its last 40 changes (title, detail, board, deadline, start, progress, type, repeat, tags, done, deleted) with time and old → new value, including auto-moves and drags. Open a task and expand “History”. The history lives inside the task, so it syncs with the Gist.
- **Task detail**: the Edit screen has a green ✓ Done button (↩ Reopen for finished tasks; it also saves what you typed). When opened from a board's dialog or from Today's focus it has a ← Back button, and Save / Done / Delete return to that list.
- **Quadrant dialog**: on a phone the four boards are small, so double-tap a board title (Backlog, Now, Next, Hand off, Maybe) or tap its expand icon to open all of that board's tasks in a full-size dialog with full titles. Tick, edit or add tasks right there.
- **Copy all**: in a board's dialog, one button copies every task of that board to the clipboard as a Markdown table (title, deadline, status, progress, tags, repeat, start, created, detail) — ready to paste into an AI chat. It respects the quick-search filter.
- **Personal / Business**: every task has a Type checkbox in the Add and Edit forms. Unchecked (default) = Business; checked = 🔒 Personal, shown with a 🔒 in front of the title (always visible, even on narrow cards) and included as a Type column in Copy all.
- **Progress**: set 0–100 % on any task (slider, number box or 0/25/50/75/100 quick buttons). A thin bar and the percentage show on the card; done tasks count as 100 %. Repeating tasks start each new cycle at 0 %.
- **Repeating tasks**: set Repeat (every day / week / month) when adding or editing a task. Completing it keeps it in Done for the rest of the cycle, then it comes back on its original board (the one you placed it in — not where auto-promote moved it) the day after the deadline, with the next deadline set (same weekday for weekly). Done late → it returns the next day. Repeating tasks are never auto-cleared and show a 🔁 on the card.
- **Celebration**: completing a task pops the card, bursts confetti and flies the task down into the Done strip (haptic tick on phones). Plays in Matrix, Table and the Today's focus pop-up; turn it off in ⚙.
- **Today's focus**: when the app opens, a small pop-up lists every active task that is overdue or due today (tick ○ to finish it, tap to edit). Shown once per session and day, only if there is something to show; tap the mood text in the footer to reopen it, or switch it off in ⚙.
- **Daily backgrounds**: a colour and emoji theme for every day — Mon power-up, Tue meetings, Wed comfy, Thu no-mental day, Fri remote, **Sat chill at home, Sun rest & recharge** (soft lavender / mint), light and dark.
- **Auto-promote**: an active task whose deadline is within 2 days (not yet overdue) moves up one urgency level automatically — **Next → Now**, **Maybe → Hand off** — with a toast and Undo. Backlog, Hand off, Now and done tasks are never touched. Each task is promoted once per deadline, so moving it back by hand (or Undo) sticks; editing the deadline re-arms it. Change or turn off the threshold in ⚙.
- **Backup & housekeeping**: ⚙ → Export backup (.json) / Import backup (merges, newer local edits win); optional auto-clear of done tasks after 7–60 days; Compact cards (one line, status by colour + Santa) for phones.
- **Quick search**: always-visible search box under the header (press `/` to focus) — Matrix and Table filter as you type by title, detail or tag name, matches highlighted. Esc clears it. Type `#tag` (or tap a tag pill) to filter by tag only.
- **Phone in landscape**: Backlog on the left and the 2x2 matrix filling the screen, so everything is visible at once.
- **Offline-first** with Gist sync (merged per task by `updatedAt`).
- **Version footer**: shows the build date as `yyyymmdd`; it is updated with every change.

## Deploy to GitHub Pages

1. Push all files to the `main` branch of your repository.
2. Open **Settings → Pages** → Source: *Deploy from a branch* → `main` / `/ (root)`.
3. Open `https://<user>.github.io/<repo>/`. Later pushes to `main` are deployed automatically (about a minute).

If the app still shows an old version, fully close it and open it again so the service worker can load the new files.

## Connect a Gist

1. GitHub → Settings → Developer settings → **Personal access tokens → Tokens (classic)** → generate a token with only the **`gist`** scope.
2. Open the app → ⚙ → paste the token → **Create new Gist** (or paste an existing Gist ID) → **Save & sync**.
3. On another device, paste the same token and Gist ID.

The token is stored in plain text in that browser only, never in the code. Give it nothing beyond the `gist` scope, and revoke it on GitHub if a device is lost.

## Install on Android

Chrome → menu ⋮ → **Install app** (or ⚙ → Install app). Long-press the app icon for the **Add task** shortcut. Turn on auto-rotate to use the landscape layout.

## Data notes

- Data from older versions is migrated automatically: `Inbox` becomes `Backlog`, and new fields (`detail`, `order`, `doneFrom`, `start`) start empty.
- Deleted tasks are kept as tombstones for 30 days so that deletions sync correctly between devices.
- Device clocks should be correct: sync conflicts are resolved by the most recent edit time.
