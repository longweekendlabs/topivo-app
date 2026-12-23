# Topivo

**Your screen's hidden layer.**

A notch sits at the top centre of your screen. Leave it alone and it shows the time, your CPU, memory and GPU, a running timer, the song that is playing, or which coding agent is waiting for you. Move your cursor to it and it opens into a panel with your timers, notes, clipboard, music, files and agents. Move away and it folds back. Notes, scripts and settings stay on your computer: there is no account and no tracking.

### [Download the latest release](https://github.com/longweekendlabs/topivo-app/releases/latest)

<p align="center">
  <img src=".github/assets/demo.webp" alt="Topivo opening from the top of the screen: timer, notes, shelf, music, a game, then an agent asking for permission" width="100%">
</p>

## A notch that is doing something while it waits

<p align="center">
  <img src=".github/assets/pill-dark.png" alt="The collapsed notch showing an LED clock and system meters" width="466">
</p>

The collapsed notch is a live LED readout, not a button. It shows a dot-matrix clock with CPU, RAM, GPU and VRAM meters, or the time left on a Pomodoro or a countdown, a scrolling now-playing ticker, the note you pinned, or what your agent is up to. Each one slides in at its own width, and the notch buzzes when something finishes.

Open it and you get a dock of drawn keys with a small LED under each. A key that wants your attention, an agent waiting or a timer over time, carries a pulsing badge. The dark theme is a dot-matrix display, the light one an ink-on-daylight LCD, and both can follow your operating system.

<p align="center">
  <img src=".github/assets/panel-dark.png" alt="The Pomodoro panel in the dark theme" width="46%">
  <img src=".github/assets/panel-light.png" alt="The Pomodoro panel in the light daylight LCD theme" width="46%">
</p>

## Your coding agents, in the notch

<p align="center">
  <img src=".github/assets/agents.webp" alt="The Agents panel with a Claude Code permission request and Allow and Deny keys" width="80%">
</p>

Claude Code, Codex and Hermes sessions each get a row that says who is working, in which folder, and what they are doing: working, waiting for you, finished, or stopped with an error. When Claude Code or Codex asks for a permission, a card opens with the command and three answers: Allow, Deny, or Terminal. If you do nothing, or Topivo is not running, the agent asks in the terminal as usual, so Topivo never blocks an agent. Click a session to jump to its window.

When an agent finishes, fails or needs you, the notch grows into a card with the agent, the project and its last words, and a button that takes you straight to its window. A finished card folds away on its own after a few seconds; a question stays until it is answered.

Connecting an agent is one click under Agents, Setup. Topivo adds its hooks to that agent's own config and keeps a backup of the file.

## Timers you notice from another window

<p align="center">
  <img src=".github/assets/timer.webp" alt="The timer in red, counting past zero" width="80%">
</p>

Pomodoro is a seven-segment LED clock with phase colours and streak dots, 25, 5 and 15 minutes by default and yours to change. After a full cycle it tells you to stand up.

Timer is a meeting countdown: 5, 10, 15, 30 or 60 minutes, or any length you set. It turns amber near the end, chimes and buzzes at zero, and then keeps counting into minus until you stop it, nudging you again every five minutes. +1 MIN adds a minute.

## Notes, clipboard and files within reach

<p align="center">
  <img src=".github/assets/notes-light.webp" alt="Three notes in the light theme" width="80%">
</p>

Write notes in the panel, open a quick note from the tray, and pin one to the notch. The clipboard keeps your recent snippets and copies one back with a click; on KDE it reads Klipper's own history instead of running a second clipboard manager.

Drop a file on the closed notch and it is parked on the Shelf. Drag it back out into a chat, an email or a folder when you need it. The camera key takes a region screenshot with your desktop's own tool, saves it to Pictures/Topivo, copies it, and parks it on the Shelf.

## Music without opening the player

<p align="center">
  <img src=".github/assets/music.webp" alt="The Music panel with album art, progress and transport keys" width="80%">
</p>

Now playing with album art, a colour glow taken from the artwork, a progress bar and transport controls. It follows Spotify and browser media such as YouTube. Linux today, through MPRIS.

## Keep the laptop awake, or make it quiet

Awake stops the computer sleeping or the screen dimming for as long as you choose. Power switches between Power Saver, Cool, Balanced and Gaming, and shows live temperatures, clock speed and fans while it does. It offers only the modes your computer supports. Both are Linux features.

## A teleprompter under your webcam

Load a script and read it as a classic scrolling strip or one word at a time, with speed, text size and glass opacity on LED dials.

## Games for the boring part of a meeting

<p align="center">
  <img src=".github/assets/games.webp" alt="A game of Snake on the LCD screen" width="80%">
</p>

Snake, Brick Breaker and Hop Runner on the panel's LCD screen. Pop any of them out into a floating, see-through window and keep playing while something else is on screen.

## It gets out of the way on its own

When a fullscreen or maximized window comes to the front, or you have been idle, the notch retreats to a thin glowing sliver. Things that need you still get through: a running timer or a waiting agent keeps it out, and a finished agent slides it out for a few seconds.

## The rest

Six accent colours. A Buy me a coffee link in the tray menu and on the About page. A monitor picker and show-on-all-desktops. Launch on startup. Every feature can be switched off, and the dock order is yours to set. On KDE Wayland, an optional Touchpad Edges feature turns swipes along the touchpad's edges into shortcuts; it is off by default.

## Download

Fedora and Debian packages, a portable Linux tar.gz, and a per-user Windows installer that needs no administrator rights are on the [releases page](https://github.com/longweekendlabs/topivo-app/releases/latest). Agents, Notes, Timer and the GPU meters are built to work on Windows too; Music, Awake, Power and Touchpad Edges are Linux only for now.

On Linux, Topivo runs under XWayland and sets this up itself, because native Wayland does not let a window place itself against the screen edge. The Windows version is newer and less tested than the Linux one, so please report what you find.

## Support Topivo

Topivo is free, with no ads, no account and no subscription. If it makes your day a little easier, you can [buy me a coffee](https://github.com/sponsors/longweekendlabs).

## Feedback

[Open an issue](https://github.com/longweekendlabs/topivo-app/issues) for a bug or a request.

## License

Free under the MIT License: no licence key, no trial, no subscription. See [LICENSE](LICENSE).

Topivo uses Qt through PySide6, under the [GNU LGPL version 3](https://www.gnu.org/licenses/lgpl-3.0.html).

© 2026 Long Weekend Labs

---

Made with ♥ by **[Long Weekend Labs](https://github.com/longweekendlabs)**
