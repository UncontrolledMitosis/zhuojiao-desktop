<p align="center">
  <img src="docs/readme/r21-home-en.png" alt="Desk Corner showing the workday countdown, tasks, Garden, Pond and mood check-in" width="100%">
</p>

<h1 align="center">Desk Corner (桌角)</h1>

<p align="center">
  A little company for your workday.
</p>

<p align="center">
  Windows 10 and 11 · Works offline · No account needed
</p>

<p align="center">
  <a href="https://github.com/UncontrolledMitosis/zhuojiao-desktop/releases/download/v2.0.0-R21/Desk_Corner_R21_Windows.zip">Download R21 for Windows</a>
  ·
  <a href="https://github.com/UncontrolledMitosis/zhuojiao-desktop/releases/tag/v2.0.0-R21">Release notes</a>
  ·
  <a href="README.md">中文介绍</a>
</p>

---

Halfway through a meeting, you remember something you need to do on Friday. Jot it down, set a reminder and get back to the conversation. When you have a minute, check how long you’ve got until lunch or see if the carrots are ready.

Desk Corner keeps all of that within reach. Bob the cat or Doggo the pup can sit in the corner of your screen while you work. If you need the space, you can hide your pet for a while.

**One download includes English and Simplified Chinese.** If your Windows display language is Chinese, Desk Corner opens in Simplified Chinese the first time. Otherwise, it opens in English. To switch, go to **Settings → Appearance → Language**. If you’re looking at the Chinese interface, choose **设置 → 外观 → 语言 → English**.

## What it is

- A countdown that follows your work hours, lunch break and days off.
- Notes that save as you type, plus tasks with optional reminders.
- A Garden that keeps growing when the app is closed and a Pond where you can fish or watch the water.
- A desktop pet who’s always up for a game or a nap.

## What it is not

There’s no streak to keep up and no penalty for taking a week off. Desk Corner keeps your work on your PC and doesn’t sync it between devices.

## Features

**Your workday.** Set your hours and watch the countdown tick by in seconds. Give a note its own color so it’s easy to spot. Add a due date or a reminder to a task, then see what you’ve finished in your daily recap.

**A moment to yourself.** Pick a face that fits your mood. You can change it anytime today. Plant a mystery seed and watch a tiny question mark grow until you see what’s sprouted. At the Pond, keep a favorite fish in your tank or sell your catch for coins.

**Two pets, eight coats.** In **Settings → Desktop companion**, pick Bob or Doggo and choose a coat. Bob comes in Ginger, Siamese, Silver tabby and Cocoa tuxedo. Doggo comes in Husky, Honey Toast, Black Sesame and Cocoa. Each remembers the last coat you picked.

![Doggo’s four coats, awake and asleep](docs/readme/r21-coats.png)

Right-click your pet to play, give a treat or let them take a nap. A pat wakes them up. If you lose sight of your companion, choose **Find Bob** or **Find Doggo**.

## Optional presence nudge

**Stay active** is off by default. When enabled, it moves the pointer one pixel and back after two minutes of inactivity. It never clicks, types or sends messages.

Each app handles idle time differently. Some may still show you as away. Please follow your workplace’s policies.

## Offline & privacy

Desk Corner works offline. Both languages use the same local save, so switching languages keeps your notes, tasks, coats and progress. Your own words stay as you wrote them.

- Save file — `%APPDATA%\ZhuoJiao\data.json`
- Previous backup — `%APPDATA%\ZhuoJiao\data.bak`
- Language preference — `%APPDATA%\ZhuoJiao\language.json`
- Error log — `%APPDATA%\ZhuoJiao\error.log`

Quit Desk Corner before copying your save to another PC. For portable mode, create an empty `portable.txt` beside `App\bootstrap.py`. Run `App\Test R21.bat` to try the app with a separate test profile.

## Tech

Desk Corner runs on 64-bit Windows 10 or 11. It needs 64-bit Python 3.11–3.14 with Tk, .NET Framework 4.7.2 or later, and Microsoft Edge WebView2 Runtime. The ZIP includes the Python packages.

The main window uses pywebview and WebView2. A separate process draws your pet. Both languages use the same code in the `App` folder.

## Status

To get started with [R21](https://github.com/UncontrolledMitosis/zhuojiao-desktop/releases/tag/v2.0.0-R21) on Windows, download [Desk_Corner_R21_Windows.zip](https://github.com/UncontrolledMitosis/zhuojiao-desktop/releases/download/v2.0.0-R21/Desk_Corner_R21_Windows.zip) under **Assets**. Extract the whole ZIP into a new folder. Open the `Desk Corner` folder and double-click `Open Desk Corner.bat`.

If you’re upgrading, choose **Quit** in the old version and back up `data.json` first. The **×** button only hides the window.

When you switch languages, Desk Corner saves your changes and restarts. If you have a task or quick note in progress, the app will ask you to save or clear it first.

All 299 regression checks passed on the extracted Windows build. We switched languages in Settings, checked our saved notes and tasks, and compared all eight coats awake and asleep. We still need to track memory use and window recovery over several days.

See the [bilingual R21 guide](docs/Desk_Corner_Guide_R21.pdf) for setup, backups and window recovery.

If you [report a bug](https://github.com/UncontrolledMitosis/zhuojiao-desktop/issues), please include the release, the language you chose, your Windows version and the steps to reproduce it. Hide personal details in screenshots.

## Support

I work on Desk Corner in my spare time. If it makes your day a little nicer, you can buy me a coffee. Every feature is free to use.

<p align="center">
  <img src="docs/support/wechat.png" width="260" alt="WeChat support QR code">
</p>

## License

[MIT](LICENSE) © 2026 UncontrolledMitosis. See [third-party notices](THIRD_PARTY_NOTICES.md) for the licenses that apply to bundled components.
