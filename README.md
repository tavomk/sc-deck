<p align="center">
  <img src="docs/logo.svg" width="96" alt="SC Deck logo">
</p>

<h1 align="center">SC·DECK</h1>

<p align="center">
  A touch button panel for <b>Star Citizen</b> on your tablet or phone.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download the latest version</b></a> · Windows 10/11 · English / Español
</p>

<p align="center">
  <img src="docs/panel-tablet.png" alt="SC Deck on a tablet: Flight mode with a fixed column, a big Flight Ready button, Power and Landing groups, quantum travel, shield ring and ship status widgets, and a route note" width="820">
</p>

---

## What is it?

SC Deck turns any tablet or phone into a button panel for Star Citizen, like a Stream Deck without buying any hardware.

- **On your PC** you install the SC Deck app. It receives your taps and sends them to the game as real key presses and mouse clicks.
- **On your tablet or phone** you open a web page in the browser (Safari, Chrome…). There's no app to install.

Build it however you like: a mode for each activity, your own buttons, your own keys and your own icons. And with the game's telemetry, the panel shows what's really going on in your ship.

## Features

### 🎛️ A mode for every activity
- **Ship:** Flight, Combat, Mining, Salvage, Cargo, or your own modes.
- **On foot:** FPS, EVA, or your own modes.
- Each new mode starts from a **template**, a blank page, or a copy of another mode.
- Buttons can **jump to another mode**, **toggle between two modes**, or switch to *On foot* / *Ship*.

### ⛏️ Mining signature reader <sup>beta</sup>
Point your scanner at a rock and the panel tells you **what ore it is, how many rocks and the rarity**.
- Drag a box over the signature number once, hit **Test now**, done.
- Knows all 26 ship-mining ores (4.10 values) plus salvage panels.
- **Choose which ores alert you**, grouped by rarity. You get a chime on the panel (and vibration on Android); the others still show, silently.
- Reads only that small box, about twice a second, and only while Star Citizen is the active window. Screen reading only: no memory reading, no input automation. Text recognition (PaddleOCR) is built in, nothing to install.

<p align="center">
  <img src="docs/panel-mining.png" alt="Mining mode: the signature bar shows ×2 Quantainium, Legendary, 6,340; below, a mining mode switch, fire laser, power and module buttons, a slide-to-jettison control and character status" width="600">
  <img src="docs/panel-phone.png" alt="The same Mining mode on a phone in portrait" width="190">
</p>

### 📡 Game telemetry <sup>beta</sup>
SC Deck can read Star Citizen's own local telemetry. It's read-only: nothing is sent to the game this way.
- **Food and water** always in sight in the panel's top bar, turning amber and then red when they run low.
- **LEDs show the real game state:** landing gear and VTOL (with deploying / retracting), lights, power, thrusters, shields, weapons, decoupled, cruise, quantum / mining / salvage / scan modes, doors and gimbal.
- **Ship / On foot switches by itself**, and the panel shows the name of your ship.
- Turn it on in **Settings › Game telemetry**: the one command you need is shown there, ready to copy.

<p align="center">
  <img src="docs/pc-telemetry.png" alt="Settings, Game telemetry: connected, Drake Cutlass Black" width="520">
</p>

### 🧩 Widgets
Put live game data next to your buttons, as a slim bar above the mode or as a block of any size:
- **Mining signature**, **Character status** (food, water, oxygen, health), **Ship status** (shields, hull, hydrogen, quantum fuel), **Quantum travel** (destination, time left, distance), **Location** (place, jurisdiction, armistice, CrimeStat), **Current ship**, **Power triangle** and **Shield ring**.

### 🎚️ Control types
Every button can look and feel different:
- **Button** in 8 styles: card, 3D keycap, glass, octagon, outline, round, backlit or pill.
- **Fader** and **switch** for on/off buttons, including a landing-gear lever with three lights.
- **Confirm before sending:** slide to confirm, hold to confirm, guarded cover, arm & fire, or double tap. Self destruct and eject never fire by accident.

### ⌨️ Uses your keys
- Reads your `actionmaps.xml`, so every button uses **your** key even if you changed your controls. Change a key in the game and SC Deck picks it up by itself.
- **Default keys from the game:** SC Deck reads the default bindings from the game files (`Data.p4k`, read-only), so actions you never rebound still show the right key.
- **Key combos** (Ctrl, Alt, Shift + key) and **mouse** (left, right, middle, wheel, side buttons). Mix any keys with any number of mouse buttons in one binding.
- **Button types:** tap, hold (while touched or for a fixed time), on/off toggle, step sequence, and **repeat every X ms** (while touched or N times).
- **Hold during:** keep a key or mouse button held while a repeat or a sequence runs (for example, hold left click + wheel up × 5).
- **Dual function:** tap does one thing and hold does another.

### 🧱 Free layout
- Columns × rows grid, with buttons in different sizes.
- **Vertical groups** that stack several buttons in one column, with an optional title.
- **Sections**, separators, spacers and **notes** you can edit from the PC or the panel.
- A **fixed column** on the left or right, and **floating buttons** anchored to 9 points of the screen.
- **Pages** inside a mode: swipe or use the arrows.
- Works on any screen: 8″ to 13″ tablets, phones in landscape or portrait, and ultrawide touch bars. The screen stays on while the panel is open.

### 💡 LEDs that stay in sync
- On/off buttons show an LED. With telemetry it shows the real state; without it, pressing the key on your **keyboard** (for example N for the landing gear) still flips the panel's LED.
- LEDs also stay in sync **between panels**: use a tablet and a phone and both show the same.

### 🎨 Themes
- **15 panel themes**, many inspired by ship manufacturers: SC Deck, Violet LED, Corporate blue, Industrial amber, Ivory and gold, Tactical green, Crimson, Neon pink, Hazard yellow, Freighter teal, Sky and white, Ancient bronze, Jade, Pioneer orange and White LED.
- **Custom theme:** pick your own background, button, text and accent colors plus a font.
- Adjust the **LED glow**, the **button corners** and an **accent color**. Give **each mode its own theme**, for example Mining in amber.

<p align="center">
  <img src="docs/panel-themes.png" alt="The same panel in the Neon pink, Industrial amber and Sky and white themes" width="900">
</p>

### 🖼️ Icons and look
- **~9,680 built-in icons** that work offline: 40 Star Citizen icons, Tabler and Game Icons. Search in English or Spanish, or **upload your own PNG or SVG**.
- For each button pick the color, icon size, text size, icon on top / on the left / icon only, alignment, and whether it shows the key.

### 🖥️ PC app
- **My Deck:** an editor with a to-scale preview of any screen size. Undo/redo, copy buttons to another mode, reorder modes by dragging them.
- **Mining:** set up the signature reader and choose your alerts.
- **Key mapping:** shows which key each action uses and warns about conflicts or unassigned actions.
- **Log:** shows live what the panel sent and which key went to the game.
- **Settings:** appearance, telemetry, language, backup (`.scdeck` files), administrator rights and the firewall rule.

<p align="center">
  <img src="docs/pc-my-deck.png" alt="My Deck editor on the PC, editing the Cruise button" width="820">
</p>

<p align="center">
  <img src="docs/pc-mining.png" alt="Mining page: reader on, reading Quantainium ×2, and the ore alerts grouped by rarity" width="410">
  <img src="docs/pc-appearance.png" alt="Settings, Panel appearance with the 15 themes and the custom theme" width="410">
</p>

<p align="center">
  <img src="docs/pc-icons.png" alt="Icon picker searching for missile" width="600">
</p>

### 🔒 Safe by design
- Every new device must be **approved** on the PC before it can send keys, and you can see its IP.
- Keys are only sent while **Star Citizen is the active window** (on by default), and system shortcuts (Windows key, Alt+Tab, Ctrl+Alt+Del…) are always blocked.
- Importing a `.scdeck` shows which keys each button sends before applying it.

### 🔄 Updates itself
On start, the app checks for new versions. It only installs **signed** updates, waits until you close Star Citizen, and keeps your Deck and settings. Panels reload by themselves.

---

## Install

1. Download **`SC-Deck_x.y.z_x64-setup.exe`** from [Releases](../../releases/latest).
2. Run it. Windows will show **SmartScreen** ("Windows protected your PC") because the app has no commercial certificate. Click **More info › Run anyway**. This only happens on the first install.
3. The installer creates the **firewall** rule so your tablet or phone can connect.

## Getting started

1. Open **SC Deck** on the PC and go to **Connection**.
2. Scan the **QR code** with your tablet or phone. It must be on the **same WiFi network** as the PC.
3. "New device" shows up on the PC: click **Approve**.
4. In the panel's browser, use **Share › Add to Home Screen** to get it full screen.
5. Check **Key mapping**, then customize your Deck in **My Deck**. When you're done, click **Save and send to panels**.
6. Optional: turn on **Settings › Game telemetry**, and set up the signature reader in **Mining**.

To switch languages, go to **Settings › Language**. Each panel can also use the ES / EN toggle at the top.

## Troubleshooting

| Problem | Fix |
|---|---|
| The panel won't connect | In Windows, the PC's network must be **Private**. Check the rule in **Settings › Windows › Create / repair rule**. Make sure both devices are on the same WiFi. |
| I tap a button and the game doesn't react | If Star Citizen runs **as administrator**, SC Deck must too (**Settings › Windows**). Check in **Log** which key was sent, and in **Key mapping** that the action has a key. |
| A button says "Unassigned" | That action has no key in your controls. Assign one in the game, or capture a key in **Key mapping** or on the button. |
| Telemetry says "Waiting for the game…" | Run the command shown in **Settings › Game telemetry** once, then close and reopen the RSI launcher and the game. |
| The signature reader doesn't read | Play in **borderless** window mode (fullscreen exclusive can't be captured), and in **Mining › Test now** check that the box fits the number. |
| I want to move my Deck to another PC | **Settings › Export** creates a `.scdeck` file. On the other PC use **Import**. |

## FAQ

**Can I get banned?** SC Deck simulates a keyboard and mouse, like Stream Deck or VoiceAttack. It only reads configuration and log files, the game's own local telemetry and, for the signature reader, a small part of the screen. It doesn't touch the game process or its memory. Use it as a button shortcut, not to automate gameplay.

**Does it work with iPad, Android, iPhone…?** Yes, with any device that has a modern browser.

**Where is my configuration saved?** In `%APPDATA%\cl.scdeck.app\`. Updates don't erase it.

---

## Credits

- [Tabler Icons](https://tabler.io/icons) — Paweł Kuna — MIT
- [Game Icons](https://game-icons.net) — Lorc, Delapouite and contributors — CC BY 3.0
- Star Citizen icons drawn for SC Deck.
- Signature reader: [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) (PP-OCR models), [MNN](https://github.com/alibaba/MNN) and [ocr-rs](https://github.com/zibo-chen/rust-paddle-ocr) — Apache 2.0
- Fonts: Chakra Petch, Exo 2, Rajdhani, Saira Condensed, Lexend, Oxanium, Orbitron, Barlow Condensed, Titillium Web, Cinzel, Inter and JetBrains Mono (SIL Open Font License).

> SC Deck is a fan project, not affiliated with Cloud Imperium Games. Star Citizen® is a trademark of Cloud Imperium Rights LLC.
