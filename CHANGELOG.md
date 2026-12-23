# Changelog

## [0.6.0] - 2026-12-23

The first public release, for Linux and Windows.

### Added
- Agents: your Claude Code, Codex and Hermes sessions in the notch, each showing
  whether it is working, waiting for you, finished or stopped with an error.
  Claude Code and Codex permission requests open the panel with Allow, Deny and
  Terminal. A timeout, or Topivo not running, falls back to the agent's own
  prompt, so Topivo never blocks an agent. Click a session to jump to its window.
  Connecting one adds hooks to that agent's config and keeps a backup of the file.
- Timer: a countdown that turns amber near the end, chimes at zero and keeps
  counting into minus until you stop it.
- Notes: write in the panel, open a quick note from the tray, pin one to the notch.
- Screenshot: the camera key uses your desktop's own region capture, saves to
  Pictures/Topivo, copies the image and parks it on the Shelf.
- GPU and VRAM meters next to CPU and RAM (NVIDIA on Linux and Windows, AMD on
  Linux). A sleeping laptop GPU is never woken up just to be measured.
- Awake (Linux): keep the computer or the screen from sleeping for as long as you
  choose. It names any other app that is also keeping the computer awake.
- Power (Linux): Power Saver, Cool, Balanced and Gaming, with live temperatures,
  clock speed and fans. Only the modes your computer supports are offered.
- Touchpad Edges (KDE Wayland): swipes along the touchpad's edges as shortcuts.
  Off by default.
- Shelf: drop a file on the closed notch to park it, and drag it back out into a
  chat, a mail or a folder. Images show a thumbnail.
- A Buy me a coffee link in the tray menu and on the About page. Nothing is
  checked or sent anywhere.

### Changed
- New icon: the notch peeking down from the top of the screen with two LED eyes.
- The text tabs are now a dock of drawn keys with an LED under each. Settings,
  Plugins sets their order.
- Hovering the notch opens what it was showing instead of the last tab you used.
- A running timer or a waiting agent keeps the notch visible over a fullscreen
  window.
- Number fields and sliders are LED modules, empty screens are readable, and tabs
  fade in with a small settle.
- Check for Updates opens the releases page. Topivo never checks on its own.

### Fixed
- Topivo could crash when an audio output went away, such as headphones being
  unplugged. Qt's audio backend held a connection open inside Topivo; the chime
  now plays through a short-lived system player.
- Idle CPU dropped from about 3% to about 1%, and from about 18% to under 2%
  while music plays. The song ticker used to redraw every LED dot 30 times a second.
- Links and system tools opened from the packaged Linux app no longer load
  Topivo's own libraries, which could stop a browser from starting.
- The Windows installer closes a running copy before replacing it, and uninstalling
  removes the sign-in entry.
- The Clipboard list scrolls instead of squeezing its rows together.
