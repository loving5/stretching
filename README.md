Stretching is a lightweight, non-obtrusive Windows tray app that reminds you to check your posture, stretch, move, and drink water. It runs quietly in the notification area, has no main window, and makes no network requests.

<img width="639" height="33" alt="image" src="https://github.com/user-attachments/assets/29a7aaf5-6aff-47af-a951-bbbd3882d544" />


## Highlights
- Four reminder categories: Posture, Stretch, Movement, Water
- Reminder interval from 1 to 240 minutes (default 30)
- Snooze for 5, 10, 15, or 20 minutes (default 5)
- Pause and resume from the tray menu
- Custom messages via `%LOCALAPPDATA%\Stretching\messages.json`
- Sleep and lock aware
- Two editions: lightweight (~115 KB) or portable (nothing to install)
- Local-only: no accounts, telemetry, ads, or internet

<img width="342" height="332" alt="image" src="https://github.com/user-attachments/assets/db7ce617-345b-4b42-b129-74ba723042e4" />

## Download

Two editions are available on the [Releases page](https://github.com/loving5/stretching/releases):

- **Lightweight** — `Stretching-v1.1.1-win-x64.zip` (~115 KB). Needs the free **.NET 10 Desktop Runtime** installed once: get the **Windows x64** installer from [Microsoft's official download page](https://dotnet.microsoft.com/download/dotnet/10.0). If the runtime is missing, Windows shows a prompt with a button that opens that page.
- **Portable** — `Stretching-v1.1.1-win-x64-portable.zip` (~44 MB). Nothing to install; it is a bigger download because the runtime is built in.

Not sure which? Pick **portable** for zero setup, or **lightweight** if you already have .NET 10 or don't mind a one-time install.

Extract the ZIP and run `Stretching.exe`.

## Requirements
- 64-bit Windows. Windows 11 is tested; Windows 10 22H2 is best-effort.
- Lightweight edition: the .NET 10 Desktop Runtime (free, from Microsoft; its installer asks for admin rights once).
- Portable edition: nothing — no .NET install and no admin rights needed.

## First launch
The app is unsigned, so Windows SmartScreen may warn about an unknown publisher. Choose **More info**, then **Run anyway**, if you downloaded it from this release.

On startup, a notification confirms the app is running and shows when the first reminder will appear. After that it sits quietly in the tray. (If Windows notifications or Focus Assist are off, the notification is skipped.)

## SHA256
- `Stretching-v1.1.1-win-x64.zip` — `D90BB51FE5D76716C46AAF38CDFE7EBAB21A062FD9782F28470D29437C33C021`
- `Stretching-v1.1.1-win-x64-portable.zip` — `57FF4D8E0450C4FA11E8B3C647CD85974DC550D397C651524C99C6A34949D1F9`

See the README in the ZIP for full usage, settings, and custom-message details.

**License:** MIT
