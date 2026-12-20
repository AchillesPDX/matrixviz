# matrixviz user guide

*Easier to read, with sharp animations: **https://achillespdx.github.io/matrixviz/guide.html***

matrixviz turns an Adafruit MatrixPortal S3 and two 64x32 LED panels into a music visualizer. A small app on your
computer (the *sender*) sends it the sound your computer is playing, and the display draws one of 37 scenes from it:
spectrums, lightning, fireworks, lasers, aurora, and more. Everything is drawn on the display itself.

- [What you need](#what-you-need)
- [Installing](#installing)
- [First start](#first-start)
- [Sending it your music](#sending-it-your-music)
- [A microphone (optional)](#a-microphone-optional)
- [The phone page](#the-phone-page)
- [The buttons on the display](#the-buttons-on-the-display)
- [When it's quiet](#when-its-quiet)
- [Updates](#updates)
- [The scenes](#the-scenes)
- [Troubleshooting](#troubleshooting)

## What you need

- An **Adafruit MatrixPortal S3** and **two 64x32 HUB75 LED panels**, either side by side (128x32) or stacked
  (64x64), with a 5 V power supply for the panels.
- A **2.4 GHz Wi-Fi network**. The display and the computer playing the music need to be on the same network (a
  "guest" network usually keeps devices apart).
- A **Windows PC** or a **Mac** (macOS 14.2 or later) that plays the music. The sender hears everything the
  computer plays: Spotify, a browser, a game, anything.
- For installing: a computer with **Chrome or Edge** and a **USB-C cable that carries data**.
- Optional: an **I2S microphone** such as the INMP441, so the display can hear music in the room with no computer
  (see [A microphone](#a-microphone-optional)).

## Installing

Open the web installer at **https://achillespdx.github.io/matrixviz/** in Chrome or Edge, plug the MatrixPortal into
the computer, click **Install matrixviz**, pick the board and choose Install. It takes about two minutes. Installing
erases the board first (including any other firmware and its settings).

If the board already has Adafruit's drag-and-drop installer: double-press the board's RESET button, and drag
`matrixviz.uf2` from the [latest release](../../releases/latest) onto the **MATRXS3BOOT** drive that appears.

## First start

With no Wi-Fi saved, the display walks you through three steps on its own screen. The two buttons on the board are
**UP** and **DOWN**.

1. **Screen layout.** It asks *DO THE WORDS READ RIGHT?* Press DOWN until the words read the right way round
   across both panels, then press UP.
2. **Colors.** It shows three bands labelled RED, GREEN and BLUE. Press DOWN until each band is the color its label
   says, then press UP. (Many panels have two colors swapped; this fixes it.)
3. **Wi-Fi.** It becomes a Wi-Fi hotspot called **matrixviz** and shows a QR code. Scan it with your phone's
   camera (or join the matrixviz network by hand). A setup page opens: pick your network, type its password,
   optionally give the display a name, and tap Save.

The display joins your Wi-Fi and shows the address of its phone page, usually **http://matrixviz.local** (or the
name you gave it, plus `.local`). If your phone can't open `.local` addresses, use the numbers shown instead.

## Sending it your music

**Windows:** download `matrixviz-sender.exe` from the [latest release](../../releases/latest) and open it. It
installs itself (no administrator needed) and starts with Windows. Windows may say "Windows protected your PC"
because the app isn't signed: click More info, then Run anyway. If Windows asks about networks, allow private
networks. Its icon (four little bars) sits in the taskbar by the clock, maybe under the ^ arrow.

**Mac:** download `matrixviz-sender-mac.zip` from the [latest release](../../releases/latest), open it and drag
*matrixviz sender* to Applications. The first time you open it, macOS blocks it because it isn't signed by Apple:
open System Settings > Privacy & Security, click **Open Anyway** under Security, and confirm. Allow it to find
devices on your local network and to record this computer's audio (it only listens; nothing is recorded or kept).
Its icon sits in the menu bar.

Then play some music: the display starts reacting within a second or two. The sender finds displays on the network
by itself, and only sends while something is playing.

Click the sender's icon for its menu:

- **Status:** whether it's sending, and to which display.
- **Open (name)'s page:** opens the display's phone page in your browser.
- **Pause sending.**
- **Use the USB cable when plugged in** (on by default): see below.
- **Start with Windows** / **Start at login.**
- **Uninstall** (Windows), or Quit.

**Poor Wi-Fi? Use the USB cable.** Plug the display into the computer with a USB-C data cable. The sender notices
it and sends the sound over the cable instead of Wi-Fi, which is completely steady. The display's phone page still
works over Wi-Fi, and says "over the USB cable" in its status line. Unplug it and the sender goes back to Wi-Fi by itself.
(A computer's USB port may not supply enough power for full brightness: see the power limit below.)

## A microphone (optional)

With a small I2S microphone wired to the board, the display reacts to music playing in the room, with no
computer at all. A sender always wins: while one plays, the microphone waits, and it takes over about
a second and a half after the sender stops.

**Which microphone:** a digital I2S MEMS microphone board. The INMP441 is cheap and common (often sold in packs of
three or five). Adafruit's ICS-43434 and SPH0645 boards work too. Analog microphones (MAX9814, MAX4466, the
"sound sensor" boards with a blue knob) don't.

**Wiring:** six wires, all to the holes along the bottom edge of the MatrixPortal:

| Microphone pin | MatrixPortal S3 |
|---|---|
| VDD (or 3V) | **3V** (never 5V) |
| GND | **GND** |
| SCK (or BCLK) | **A2** |
| WS (or LRCL) | **A3** |
| SD (or DOUT) | **A4** |
| L/R (or SEL) | **A1**, or GND |

Keep the wires short (under about 15 cm), and solder them if you can: jumper wires tend to crackle. The microphone
hears through a tiny hole (on the INMP441, on the side opposite the chip): point it at the room, not into the
frame.

**Turning it on:** phone page > Settings > **Microphone**:

- **Listen with a microphone:** on or off.
- **Automatic gain** (on by default): turns the microphone up or down by itself so loud and quiet rooms both fill the
  screen. The Gain slider then shows the gain it picked.
- **Gain:** a fixed gain (0 to 48 dB), used when Automatic gain is off.
- **Bass cut** (12 dB to start): turns down everything below about 250 Hz. A room's bass booms (the speakers plus
  the room itself), and without this it drowns out the mids and highs. Raise it if the spectrum is all bass; 0 turns it
  off.
- **Ignore sounds quieter than:** anything quieter counts as silence, so a fan or the fridge doesn't keep the
  scenes awake and the clock can come up. Raise it if the clock never appears in a quiet room; lower it if quiet
  music isn't heard.

Below them, a line shows how loud the room is right now. *No sound from the microphone* means it isn't wired
right. Most often the cause is SCK, WS and SD mixed up, or VDD not on 3V.

## The phone page

Open the display's address (such as http://matrixviz.local) on any phone or computer on the same network. It has
two tabs.

### Scenes

- **The scene's name**, with **‹ ›** arrows to step through the scenes. Tap the name for the full list, sorted into
  groups.
- **Favorites:** tap the **☆** star next to a scene in the list (or the star beside the brightness, for the scene
  showing) to mark it. Favorites are listed first.
- **Brightness** slider, and **New colors**, which moves the scene to its next color palette.
- **Auto-change favorites:** Off, or every 4, 8, 16 or 32 bars. The display moves to the next favorite on the
  beat. With no favorites marked, it goes through every scene.
- **Tune:** each scene's own controls (sliders, switches and choices; each one explains itself). Changes show
  straight away and are saved for that scene. **Back to the defaults** puts the scene's controls back.

The line at the top says whether the display hears music, and from which sender.

### Settings

- **When it's quiet:** what the display shows when no music plays (see [When it's quiet](#when-its-quiet)):
  *Clock and weather*, *"Play some music"*, or *Dark*.
- **Town or ZIP code** for the weather, **°F/°C**, and **12-hour/24-hour** time.
- **Sleep when the PC is off:** the screen goes dark after the sender's computer has been asleep or off for this
  long, and wakes as soon as it's back. Never, 1, 5, 15 or 30 minutes, or an hour. With the microphone on, the room
  must have been quiet that long too.
- **Name:** the display's name and address (letters, digits and dashes). Two displays with the same name: the
  second one becomes *name-2*.
- **Set up the screen layout** and **Panel colors:** the same as the first-start steps.
- **Power limit** and **Run the power test:** the display estimates how much current it draws and dims itself to
  stay under the limit. The power test finds the right limit for your power supply: the screen gets brighter step
  by step; press UP on the display at the last step that stays steady (no flicker, no reset). The display leaves
  Wi-Fi during the test and comes back after it.
- **Wi-Fi:** change the network. If the display can't join the new one within about 30 seconds, it goes back to the
  old one.
- **Microphone:** see [A microphone](#a-microphone-optional).
- **Firmware:** the version, and **Check for updates**.
- **Start over:** a factory reset. It clears Wi-Fi and every setting; the display starts like new.

## The buttons on the display

The MatrixPortal has two buttons, **UP** and **DOWN**. While a scene is showing:

| Press | Does |
|---|---|
| UP | Next scene |
| DOWN | New colors |
| Hold UP (1.5 s) | Opens the menu |
| Hold DOWN (1.5 s) | Wi-Fi setup: the display becomes the *matrixviz* hotspot again (for a new network) |

In the menu, **UP** moves to the next item, **DOWN** changes it, and **holding UP** closes the menu (it also closes
by itself after 6 seconds). The items are the brightness, the scene's own controls (DOWN raises each one a step and
wraps round at the top), **Screen layout**, and **Info**, which shows the display's name and page address.

**Factory reset without a phone:** hold UP while plugging the display in. It counts down for 5 seconds (let go to
cancel), clears everything, asks you to let go of UP, and starts like new.

## When it's quiet

About 4 seconds after the music stops, the scene fades into a clock with the weather over a backdrop that follows the
seasons (frost in winter, petals in spring, fireflies in summer, leaves in autumn), a few holidays, and the weather
outside (rain, snow, storms, fog). Music brings the scene straight back.

<img src="docs/images/clock.gif" alt="The clock and weather, with Christmas lights" width="512">

Choose *Clock and weather* (the default),
*"Play some music"* or *Dark* in Settings.

The weather comes from [Open-Meteo](https://open-meteo.com/) (free, no account) every 15 minutes, for the town or ZIP
code you give in Settings. The time comes from the internet; the time zone from the weather's location (or from
your phone, with no town set). The clock can also be picked as a scene of its own, which stays up while music plays.

## Updates

The display checks for a new version once a day. When one is out, its phone page shows **Update available** in
Settings; tap **Install**. It takes about half a minute, the display shows the progress, and your settings stay. A
damaged download is refused, and the display keeps the version it has.

Update the sender the same way you installed it: download the new one from the latest release and open it.

## The scenes

Recorded from a real display (128x32) playing music: five seconds of each, at the panels' own pixels.

### Meters and analyzers

**Spectrum:** bars with falling caps and a rippling reflection, one per band of the music.

<img src="docs/images/spectrum.gif" alt="Spectrum" width="512">

**VFD meters:** an 80s hi-fi display: a segmented spectrum, LO/HI peak meters and a BPM readout, with ghost segments and glow.

<img src="docs/images/vfd.gif" alt="VFD meters" width="512">

**Scrolling spectrum:** the music's history sliding right to left, as a spectrogram, a waveform, or both.

<img src="docs/images/scroller.gif" alt="Scrolling spectrum" width="512">

**VU meters:** two analog needle meters, low and high.

<img src="docs/images/vu.gif" alt="VU meters" width="512">

**Analyzer CRT:** the green screen of old test gear: a swept spectrum analyzer and an X-Y plot of the real sound wave.

<img src="docs/images/crt.gif" alt="Analyzer CRT" width="512">

**Oscilloscope:** the actual sound wave, with phosphor trails.

<img src="docs/images/scope.gif" alt="Oscilloscope" width="512">

**Vector display:** glowing vector lines: a 3D landscape of the spectrum rolling toward you, under a turning wireframe shape.

<img src="docs/images/vector.gif" alt="Vector display" width="512">

**Spectrum shatter:** spectrum bars that burst into shards on the beat and regrow.

<img src="docs/images/shatter.gif" alt="Spectrum shatter" width="512">

**Equalizer city:** each building a band, floors lighting up from the street; beacons on the beat.

<img src="docs/images/city.gif" alt="Equalizer city" width="512">

**Heartbeat monitor:** an ECG trace where every beat is a heartbeat, with a beating heart and BPM.

<img src="docs/images/heart.gif" alt="Heartbeat monitor" width="512">


### Electric and explosive

**Lightning storm:** rolling clouds, a bolt on each beat, rain with the loudness.

<img src="docs/images/storm.gif" alt="Lightning storm" width="512">

**Beat fireworks:** a burst the instant a beat lands, in many shapes.

<img src="docs/images/fireworks.gif" alt="Beat fireworks" width="512">

**Meteor storm:** meteors timed to hit on the beat, with flash, shockwave and debris.

<img src="docs/images/meteor.gif" alt="Meteor storm" width="512">

**Tesla spectrum:** each band's electric arc crackles as high as it is loud; a bolt jumps across on the beat.

<img src="docs/images/tesla.gif" alt="Tesla spectrum" width="512">

**Laser show:** sweeping laser beams through haze, with a beat strobe; the look changes every few beats (floor fan, corner fans, ceiling, side scanners, spinning circle, scissors, laser sheets).

<img src="docs/images/laser.gif" alt="Laser show" width="512">

**Concert pyro:** flame cannons firing on the beat.

<img src="docs/images/pyro.gif" alt="Concert pyro" width="512">

**Jacob's ladder:** an arc that strikes, climbs the rods with the beat and snaps.

<img src="docs/images/ladder.gif" alt="Jacob's ladder" width="512">

**Plasma globe:** tendrils of electricity reaching for the glass with the music; the beat touches the glass.

<img src="docs/images/plasma.gif" alt="Plasma globe" width="512">

**Shockwave mesh:** a glowing rubber-sheet grid that every beat sends a shockwave through.

<img src="docs/images/mesh.gif" alt="Shockwave mesh" width="512">

**Subwoofer:** a speaker cone pumping with the bass, blasting air on the beat.

<img src="docs/images/sub.gif" alt="Subwoofer" width="512">

**Glitch storm:** a clean spectrum that the beat tears apart with digital glitches.

<img src="docs/images/glitch.gif" alt="Glitch storm" width="512">


### Journeys

**Synthwave horizon:** a striped sun, a rushing grid floor and mountains made of the spectrum.

<img src="docs/images/horizon.gif" alt="Synthwave horizon" width="512">

**Warp speed:** star streaks; the bass sets the speed, the beat jumps to light speed.

<img src="docs/images/warp.gif" alt="Warp speed" width="512">

**Night highway:** a drive at night, a street lamp passing on each beat.

<img src="docs/images/highway.gif" alt="Night highway" width="512">

**Neon tunnel:** neon rings rushing past, one per beat.

<img src="docs/images/tunnel.gif" alt="Neon tunnel" width="512">

**Light racers:** neon trails that turn on the beat.

<img src="docs/images/racers.gif" alt="Light racers" width="512">

**Black hole:** a swirling accretion disk around a black hole.

<img src="docs/images/hole.gif" alt="Black hole" width="512">


### Nature and calm

**Music fire:** flames that leap with the music.

<img src="docs/images/inferno.gif" alt="Music fire" width="512">

**Raindrop pond:** every beat drops a stone, every new sound a raindrop; ripples spread and cross.

<img src="docs/images/pond.gif" alt="Raindrop pond" width="512">

**Firefly swarm:** fireflies that flare with their band of the music.

<img src="docs/images/fireflies.gif" alt="Firefly swarm" width="512">

**Aurora:** curtains of northern lights waving over a pine treeline.

<img src="docs/images/aurora.gif" alt="Aurora" width="512">

**Jellyfish:** glowing jellyfish that pulse upward on the beat.

<img src="docs/images/jelly.gif" alt="Jellyfish" width="512">

**Ferrofluid:** a glossy black blob whose spikes shoot out with the music.

<img src="docs/images/ferrofluid.gif" alt="Ferrofluid" width="512">


### Patterns and games

**Beat bounce:** balls that land exactly on the beat.

<img src="docs/images/bounce.gif" alt="Beat bounce" width="512">

**Color grid:** a dance floor, rearranging Mondrian blocks, or ripples.

<img src="docs/images/grid.gif" alt="Color grid" width="512">

**Life grid:** Conway's Game of Life, seeded and stepped by the beat.

<img src="docs/images/life.gif" alt="Life grid" width="512">


### Clock

**Clock and weather:** the quiet-time clock as a scene of its own.

<img src="docs/images/clock.gif" alt="Clock and weather" width="512">


## Troubleshooting

- **The display says WAITING FOR MUSIC:** the sender isn't reaching it. Check the sender's icon: *Looking for a
  display* means the computer can't see it. Both must be on the same network, and not a guest network. Or use the
  USB cable.
- **The picture stutters or freezes:** the Wi-Fi is weak where the display is. Move it or the router, or send over
  the USB cable.
- **It flickers, dims oddly or restarts when bright:** the power supply can't keep up. Run the power test
  (Settings) and keep the limit it finds.
- **Colors are wrong** (red looks green, and so on): Settings > Panel colors.
- **The picture is scrambled or upside down:** Settings > Set up the screen layout.
- **Can't open matrixviz.local:** use the address shown on the display after it starts (or the menu's Info item).
  Some Android phones don't support `.local` names.
- **New Wi-Fi network:** hold DOWN for 1.5 seconds to start the setup hotspot again, or change it in Settings.
- **The beat counts half the tempo on fast songs:** above about 150 BPM the display counts every other beat on
  purpose, which keeps the flashes on real beats.
- **The scenes never go quiet with the microphone on:** raise *Ignore sounds quieter than* (Settings >
  Microphone) a few dB above the room level shown under it.
- **Reinstall from scratch:** the web installer works any time, also over firmware that won't start.
