# Manual testing checklist

Run these checks before a release. There is no automated test project; this app's important behavior is UI, OS-event, and file-system integration.

## Build

- [ ] `dotnet build Stretching.sln` succeeds with 0 warnings and 0 errors.
- [ ] `dotnet build Stretching.sln -c Release` succeeds with 0 warnings and 0 errors.
- [ ] The app starts from both Debug and Release output.

## First run and settings file

- [ ] With no `%LOCALAPPDATA%\Stretching\settings.json`, the app starts with a 30-minute interval, a 5-minute Snooze, and all four categories enabled.
- [ ] No settings file is created until **Save** is clicked.
- [ ] On first launch, `%LOCALAPPDATA%\Stretching\messages.json` is created with 25 messages per category.
- [ ] After saving, the JSON file exists and contains the expected interval, Snooze, and category values.
- [ ] Restarting the app reloads the saved values.

## Settings window

- [ ] **Settings...** opens the window.
- [ ] Opening Settings again activates the same window; no duplicate window is created.
- [ ] **Save** applies the values and closes the window.
- [ ] **Cancel**, **Escape**, and the window **X** close without saving.
- [ ] Reopening after Cancel or X shows the last saved values.
- [ ] Unchecking all categories blocks Save with a message; the window stays open.
- [ ] Interval can be set to 1 and 240; values outside that range cannot be entered.
- [ ] Snooze duration offers 5, 10, 15, and 20 minutes; the default is 5.
- [ ] Changing the Snooze duration does not restart the current normal timer.
- [ ] Changing only categories does not restart the current normal timer.
- [ ] Changing the interval restarts a pending normal wait.
- [ ] Changing the interval during a snooze preserves the snooze; the new interval applies afterward.
- [ ] A read-only or unwritable settings location shows a save error and leaves the window open.
- [ ] If Settings was closed by Windows or another program (not X/Cancel/Escape), opening Settings again recreates it instead of crashing.

## Settings fallback

- [ ] Missing settings file: defaults are used and the app starts normally.
- [ ] Corrupt JSON: defaults are used and the app starts normally.
- [ ] Interval `0` or an out-of-range value: falls back to 30 minutes.
- [ ] Snooze value not in 5/10/15/20: falls back to 5 minutes.
- [ ] All categories `false`: all categories are enabled.
- [ ] Valid values with one unknown property: the app loads the known values and ignores the rest.
- [ ] Saving after a corrupt file replaces it with valid JSON.

## Reminder popup

- [ ] The popup appears after the configured interval.
- [ ] The popup shows a bold category heading and one message.
- [ ] The message belongs to the category shown in the heading.
- [ ] With one category enabled, only that category's messages appear.
- [ ] With multiple categories enabled, the same category is not shown twice in a row.
- [ ] The same message is not shown twice in a row when its category has more than one message.
- [ ] Long messages wrap and the popup height adjusts without clipping.
- [ ] **Done**, **Escape**, **Enter**, and **X** dismiss the popup and schedule the next normal reminder.
- [ ] The **Snooze** button shows the configured duration and schedules that delay.
- [ ] The popup remains topmost, bottom-right, and out of the taskbar.

## Custom messages

- [ ] `%LOCALAPPDATA%\Stretching\messages.json` is created on first launch with 25 messages per category.
- [ ] Restarting the app does not overwrite an existing `messages.json`.
- [ ] Editing one category and restarting uses the edited messages for that category.
- [ ] A missing category key uses the built-in defaults for that category.
- [ ] An empty array disables that category for reminders; if it is the only enabled category, the fallback message appears.
- [ ] Invalid entries are skipped.
- [ ] Malformed JSON falls back to built-in defaults and does not overwrite the file.
- [ ] A long custom message wraps and grows the popup without clipping.

## Pause and system events

- [ ] **Pause reminders** changes to **Resume reminders**, updates the tray tooltip, and hides any open popup.
- [ ] No popup appears while paused.
- [ ] **Resume reminders** restarts the pending delay.
- [ ] Pause survives lock/unlock and sleep/resume.
- [ ] Locking while the popup is open hides it; unlocking does not show a stale popup.
- [ ] Locking while waiting starts a fresh delay after unlock.
- [ ] Sleeping while the popup is open hides it; waking does not show a stale popup.
- [ ] Sleeping while waiting starts a fresh delay after resume.
- [ ] A pending snooze restarts as a full configured duration after unlock/resume.

## Tray icon and tooltip

- [ ] On startup, a notification shows "Stretching" with "Running in the background. First reminder in X minutes." and X matches the saved interval.
- [ ] With Windows notifications or Focus Assist turned off, no startup notification appears and the app still runs normally in the tray.
- [ ] The executable icon appears in Explorer.
- [ ] The tray icon is the custom stretching figure, not the generic system icon.
- [ ] The icon is sharp at 100%, 125%, 150%, and 200% scaling.
- [ ] The icon is visible on both light and dark taskbars.
- [ ] The icon is visible in the notification-area overflow flyout.
- [ ] The tooltip reads `Stretching - break reminders` while active.
- [ ] The tooltip reads `Stretching - reminders paused` while paused.
- [ ] The tooltip updates immediately after Pause/Resume.

## DPI and multi-monitor

- [ ] At 100%, 125%, 150%, and 200% scaling, no text, buttons, headings, or messages are clipped in Settings or the popup.
- [ ] The popup appears on the monitor containing the mouse cursor.
- [ ] The popup works on a monitor positioned left of or above the primary monitor (negative coordinates).
- [ ] The Settings window appears on a usable monitor.
- [ ] Mixed-DPI multi-monitor setups do not push the popup off-screen or leave it mis-sized.

## Keyboard and accessibility

- [ ] The tray icon and menu are reachable with the Windows keyboard shortcut for the notification area.
- [ ] Tab and Shift+Tab move through Settings in a sensible order.
- [ ] Tab and Shift+Tab move through the popup buttons in a sensible order.
- [ ] Space toggles a focused checkbox in Settings.
- [ ] Enter saves in Settings and dismisses the popup.
- [ ] Escape cancels Settings and dismisses the popup.
- [ ] Alt mnemonics activate the expected menu items, Settings checkboxes, and buttons.
- [ ] Focus rectangles are visible.
- [ ] Narrator reads the interval, Settings categories, the popup heading and message, and the buttons with sensible names.
- [ ] The UI remains usable in a Windows high-contrast theme.

## Process and exit

- [ ] Launching a second copy shows the “already running” message and exits.
- [ ] **Exit** while the popup is open ends the process and leaves no tray icon.
- [ ] **Exit** while Settings is open ends the process cleanly.
- [ ] No `Stretching` process remains after exiting.

## Resource-leak check

Use a Release build and built-in Windows tools. Do not add diagnostic code to the app.

Measure **Memory (private working set)** in Task Manager → Details (or the Processes tab); this is not the same as total working set or commit size.

- [ ] Start the Release build and record the baseline after it has been idle for one minute (about 7 MB private working set).
- [ ] Open and close the tray menu about 20 times (for example, toggle Pause/Resume). This warms up the WinForms UI without opening Settings.
- [ ] Set the interval to 1 minute and let 10–15 popups appear and be dismissed.
- [ ] Open and close Settings about 20 times.
- [ ] Toggle Pause/Resume about 20 times.
- [ ] Lock/unlock and sleep/resume if practical.
- [ ] Snooze a few times.
- [ ] GDI objects, USER objects, and handles return near baseline and do not grow steadily.
- [ ] Working set is stable apart from normal variation; look for a steady upward trend.
- [ ] Optional: repeat with Sysinternals Process Explorer for more detail.

Expected with `<TieredPGO>false</TieredPGO>`: the app starts at about 7 MB and settles at roughly 12 MB after 20 menu opens or 14 MB after 20 Settings opens. Without it, the same steps reached 22–24 MB because dynamic PGO re-JITs the warmed-up UI. A small native/JIT warm-up (about 0.03–0.1 MB per interaction) remains; repeated opens should not grow handles, GDI, or USER objects.

## Release package and clean machine

Two packages are published: **lightweight** (`Stretching-v1.0.0-win-x64.zip`, framework-dependent) and **portable** (`Stretching-v1.0.0-win-x64-portable.zip`, self-contained).

- [ ] Both win-x64 publishes succeed: self-contained (portable) and framework-dependent (lightweight).
- [ ] Each publish output contains `Stretching.exe` and no `.pdb`.
- [ ] `Stretching.exe` file properties show version `1.0.0` in both packages.
- [ ] Each ZIP contains `Stretching.exe`, `README.md`, and `LICENSE` inside a top-level folder matching the ZIP name.
- [ ] The SHA256 checksums match the values published with the release.
- [ ] On a clean Windows Sandbox or VM without .NET:
  - [ ] `where dotnet` fails.
  - [ ] Both ZIPs extract cleanly.
  - [ ] **Lightweight:** `Stretching.exe` shows the standard Windows "You must install or update .NET to run this application" dialog; its button opens Microsoft's official .NET download page. After installing the .NET 10 Desktop Runtime (Windows x64), the app launches normally.
  - [ ] **Portable:** `Stretching.exe` launches without an installer, .NET, or an admin prompt.
  - [ ] For each package (or at minimum the portable one): the tray icon appears and can be pinned from the overflow flyout.
  - [ ] The reminder popup shows a category heading and message; Done, Snooze, Escape, Enter, and X work.
  - [ ] Settings open, save, and persist after the app restarts.
  - [ ] Pause/Resume works and the tray tooltip updates.
  - [ ] Launching a second copy shows the already-running message.
  - [ ] Exit leaves no `Stretching` process running.
  - [ ] Only expected files are created: `%LOCALAPPDATA%\Stretching\messages.json` on first launch, `settings.json` after Save, and (portable only) the `%TEMP%\.net\Stretching` single-file extraction folder.
- [ ] SmartScreen behavior is noted and explained in the README/release notes.

## Documentation

- [ ] README instructions match the current behavior.
- [ ] Settings path, custom message path/behavior, Snooze options, privacy statement, and limitations are accurate.
- [ ] No private notes or local-only files are committed.
