# matrixviz

A music visualizer for HUB75 LED panels on an [Adafruit MatrixPortal S3](https://www.adafruit.com/product/5778)
(ESP32-S3): two 64x32 panels side by side (128x32) or stacked (64x64). A small sender app on the PC sends what the
PC is playing over Wi-Fi; the display listens to it and draws everything itself.

- **Scenes:** music fire, spectrum, raindrop pond, firefly swarm, ferrofluid, scrolling spectrum, and a clock with
  the weather. Each has sliders on the display's own phone page.
- **When it's quiet:** a clock and the weather over a backdrop that follows the seasons, a few holidays and the
  weather outside (Open-Meteo, no account). Optional sleep while the PC is off.
- **Everything on the board:** its phone page (`http://matrixviz.local`), settings, a button menu, Wi-Fi
  setup from a phone (the open hotspot "matrixviz"), and firmware updates over Wi-Fi.

This repository holds the releases only. See [Releases](../../releases).

## Installing

**Easiest: the web installer** at https://achillespdx.github.io/matrixviz/ (Chrome or Edge on a computer, a USB-C
cable). It erases the board and installs everything, including the drag-and-drop installer below.

Or, on a board that has Adafruit's drag-and-drop installer: each release carries `matrixviz.uf2`. First install: double-press the board's reset button and drag the file
onto the MATRXS3BOOT drive that appears. The display then walks you through three steps on its own screen (layout,
colors, Wi-Fi from your phone). After that it finds updates itself and asks on its phone page before installing.

Music from a Windows PC: download `matrixviz-sender.exe` from the latest release and open it; it installs itself
and sits in the tray. (The web installer page explains the "Windows protected your PC" step.)
From a Mac (macOS 14.2 or later): `matrixviz-sender-mac.zip` from the latest release, a menu-bar app; the install
page walks through macOS's first-open steps.

Factory reset: hold UP while plugging the display in, or use "Start over" on its phone page.

## License

Free for personal, hobby, educational and other noncommercial use. Selling it, or using it in a commercial product
or service, is not allowed without permission. The exact terms are the PolyForm Noncommercial License 1.0.0 in
[LICENSE.md](LICENSE.md). The firmware contains libraries under their own licenses: see [THIRD-PARTY.md](THIRD-PARTY.md).
