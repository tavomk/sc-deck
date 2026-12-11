<p align="center">
  <img src="docs/logo.svg" width="96" alt="SC Deck logo">
</p>

<h1 align="center">SC·DECK</h1>

<p align="center">
  <b>Your Star Citizen button panel, on the tablet or phone you already have.</b><br>
  Like a Stream Deck, without buying any hardware.<br>
  Free forever · Runs locally on your PC · Safe
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download the latest version</b></a> · <a href="docs/GUIDE.md">📖 Step-by-step guide</a> · Free · Windows 10/11 · English / Español
</p>

<p align="center">
  <img src="docs/hero.jpg" alt="SC Deck on a tablet in Flight mode, with a Flight Ready button, Power and Landing groups, the current ship, ship status and two rows of half-height buttons; next to it, a phone showing Mining mode" width="900">
</p>

---

## Why SC Deck

- **Free, forever.** No price, no subscription, no account.
- **Local and safe.** Everything runs on your PC and your home WiFi: no cloud, no account, and your deck and game data stay on your PC (the only outside connections are the update check on GitHub and, from 0.7, the optional community data from UEX). Each tablet or phone must be approved first, and keys are only sent while Star Citizen is the active window.
- **No hardware to buy.** Install the app on your PC, open a web page on your tablet or phone, scan a QR code. That's it.
- **It uses your keys.** SC Deck reads your Star Citizen bindings, so every button presses the key *you* use, and it knows when an action needs a long press or a double tap.
- **It knows what's going on in your ship.** With the game's own telemetry, the LEDs show the real state of your landing gear, power or lights, and the panel switches between Ship and On foot by itself.
- **It tells you what you're mining.** Point your scanner at a rock and the panel shows the ore, how many rocks and the rarity, with a sound for the ones you care about.
- **It's yours.** Your modes, your layout, your icons, 15 themes or your own colors.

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
- **Alerts with sound:** 14 built-in sounds (ping, sonar, fanfare, jackpot…) or **your own** MP3/WAV/M4A. Pick a sound per rarity or per ore, or just a silent highlight. Vibration on Android.
- The widget is readable on every theme, light ones included, with each rarity in its own color.
- Reads only that small box, about twice a second, and only while Star Citizen is the active window. Screen reading only: no memory reading, no input automation. Text recognition (PaddleOCR) is built in, nothing to install.

<p align="center">
  <img src="docs/mining.jpg" alt="Mining mode on a tablet: the signature bar shows ×2 Quantainium, Legendary, 6,340; below, a mining mode switch, fire laser, half-height module buttons, a Scan ping button repeating every 15 seconds, a slide-to-jettison control and character status" width="820">
</p>

### 📡 Game telemetry <sup>beta</sup>
SC Deck reads Star Citizen's own local telemetry. It's read-only: nothing is sent to the game this way.
- **Turn it on with one click** in **Settings › Game telemetry**. No terminal, no admin rights.
- **Food and water** always in sight in the panel's top bar, turning amber and then red when they run low.
- **LEDs show the real game state** of the toggles the game reports: landing gear and VTOL, lights, power, engines, shields and weapons power, decoupled, cruise, mining and scan modes…
- **Ship / On foot switches by itself**, and the top bar shows your ship (only while you're in one).
- Star Citizen 4.10 doesn't send shields, hull, quantum travel or location yet. The widgets for them are ready and will show up when 5.0 sends that data.

### 🧩 Widgets
Put live game data next to your buttons, as a slim bar above the mode or as a block of any size: **Mining signature**, **Character status** (food, water, oxygen, health), **Ship status** (hydrogen, shields and weapons on/off, countermeasures), **Current ship** (name, maker, speed), **Power triangle**, **Where to sell** and **Active route**.

### 💰 Market with community data (UEX)
Data shared by the community at [uexcorp.space](https://uexcorp.space), on the panel and on the **Market** page of the PC app.

<p align="center">
  <img src="docs/market.jpg" alt="The Market: on the PC, Trade routes with the profit for each route and the chosen one step by step; on a tablet, the Active route widget on step 2 of 3 next to the buttons; on a phone, Laranite prices with where to sell and where to buy, each with how old it is" width="900">
</p>

- **Prices:** look up any commodity or ore and see where it sells for more and where it's cheapest to buy, by system.
- **Trade routes:** what to buy where and where to sell it, with the profit for your cargo and budget. **Set one as your active route** and follow it step by step on every panel.
- **Items and ships:** where to buy weapons, armor and components, and where to buy or rent a ship.
- **Refinery:** the best refinery for your ore, and the refining methods compared.
- **Where to sell** and **Active route** widgets for your panel.
- **Every price shows how old it is** (green today, amber this week, red older). Data older than 30 days is hidden unless you ask for it, and odd prices are flagged.
- Read-only and optional: turn it off in **Settings › Community prices (UEX)**. No account or token needed.

### ⌨️ Buttons that do what the game expects
- Reads your `actionmaps.xml`, so every button uses **your** key even if you changed your controls. Change a key in the game and SC Deck picks it up by itself.
- **Default keys and activation modes from the game files** (`Data.p4k`, read-only): actions you never rebound still show the right key, and an action that needs a long press (power, self destruct…) or a double tap gets exactly that.
- **Key combos** (Ctrl, Alt, Shift + key) and **mouse** (left, right, middle, wheel, side buttons), mixed in one binding.
- **Button types:** tap, hold (while touched or for a fixed time), on/off toggle, step sequence, and **repeat every X ms**: while touched, N times, or **tap to start / tap again to stop**. A running repeat keeps animating on every panel until you stop it. For example, a scan ping every 15 seconds while you fly over a field.
- **Hold during:** keep a key or mouse button held while a repeat or a sequence runs.
- **Dual function:** tap does one thing and hold does another.

### 🎚️ Control types
- **Button** in 8 styles: card, 3D keycap, glass, octagon, outline, round, backlit or pill.
- **Fader** and **switch** for on/off buttons, including a landing-gear lever with three lights.
- **Confirm before sending:** slide to confirm, hold to confirm, guarded cover, arm & fire, or double tap. Self destruct and eject never fire by accident.
- Every control type and style is previewed as a small working control you can try before picking it.

### 🧱 Free layout
- Columns × rows grid, with buttons in different sizes.
- **Half-height buttons:** a row of small buttons that takes half a row, so full buttons still fit below it. Great for countermeasures, modules or anything you press less.
- **Vertical groups** that stack several buttons in one column, with an optional title.
- **Sections**, separators, spacers and **notes** you can edit from the PC or the panel.
- A **fixed column** on the left or right, and **floating buttons** anchored to 9 points of the screen.
- **Pages** inside a mode: swipe or use the arrows. Move anything to another page in one click.
- One compact top bar with the logo, modes, ship, food and water, so the buttons get the most room.
- Works on any screen: 8″ to 13″ tablets, phones in landscape or portrait, and ultrawide touch bars.

### 💡 LEDs that stay in sync
- On/off buttons show an LED. With telemetry it shows the real state; without it, pressing the key on your **keyboard** (for example N for the landing gear) still flips the panel's LED.
- LEDs also stay in sync **between panels**: use a tablet and a phone and both show the same.

### 🎨 Make it yours
- **15 panel themes**, most of them inspired by ship manufacturers: SC Deck, Violet LED, Corporate blue, Industrial amber, Ivory and gold, Tactical green, Crimson, Neon pink, Hazard yellow, Freighter teal, Sky and white, Ancient bronze, Jade, Pioneer orange and White LED. Or a **custom theme** with your own colors and font.
- **Details that combine with any theme:** button border, LED shape (circle, square, bar, diamond, ring), panel font, LED glow, corners and accent color. Give **each mode its own theme**, for example Mining in amber.
- **Tap feedback:** a visual effect (ripple, glow, scan, hologram, ring, flash, LED chase, glitch), a short click sound and vibration on Android.
- **~9,680 built-in icons** that work offline: 40 Star Citizen icons, Tabler and Game Icons. Search in English or Spanish, or **upload your own PNG or SVG**.

<p align="center">
  <img src="docs/themes.jpg" alt="The same deck in three themes: Neon pink in Flight mode, Industrial amber in Mining mode and the light Sky and white theme in Mining mode" width="900">
</p>

### 🖥️ PC app
- **My Deck:** a visual editor with a to-scale preview of your own connected tablets and phones, or any screen size. Drag from the library or click a "＋" in any empty spot to add buttons, groups, widgets and notes. Undo/redo, copy buttons to another mode, reorder modes by dragging.
- **Mining:** set up the signature reader, choose your alerts and sounds.
- **Key mapping:** shows which key each action uses and warns about conflicts or unassigned actions.
- **Log:** shows live what the panel sent and which key went to the game.
- **Settings:** appearance, tap feedback, telemetry, language, backup (`.scdeck` files), administrator rights and the firewall rule.
- Every list has a search box: type part of an action, a key ("alt n") or a category.

<p align="center">
  <img src="docs/pc-my-deck.jpg" alt="My Deck editor on the PC: modes and the add library on the left, a preview of the Flight mode for a connected iPad in the middle, and the Decoys button's look settings on the right" width="900">
</p>

<p align="center">
  <img src="docs/pc-themes.jpg" alt="Settings, Panel appearance with the 15 themes and the custom theme" width="445">
  <img src="docs/pc-tap.jpg" alt="Settings, When you tap a button: sound, vibration and nine visual effects to try" width="445">
</p>

### 🔒 Safe by design
- Every new device must be **approved** on the PC before it can send keys, and you can see its IP.
- Keys are only sent while **Star Citizen is the active window** (on by default), and system shortcuts (Windows key, Alt+Tab, Ctrl+Alt+Del…) are always blocked.
- Importing a `.scdeck` shows which keys each button sends before applying it.
- If Star Citizen runs **as administrator** and SC Deck doesn't, Windows silently drops the keys. SC Deck notices and offers to restart as administrator.

### 🔄 Updates itself
On start, the app checks for new versions. It only installs **signed** updates, waits until you close Star Citizen, and keeps your Deck and settings. Panels reload by themselves.

---

## Install

1. Download **`SC-Deck_x.y.z_x64-setup.exe`** from [Releases](../../releases/latest).
2. Run it. Windows will show **SmartScreen** ("Windows protected your PC") because the app has no commercial certificate. Click **More info › Run anyway**. This only happens on the first install.
3. The installer creates the **firewall** rule so your tablet or phone can connect.

## Getting started

> 📖 **New here?** Follow the step-by-step guide with screenshots: **[Your first panel](docs/GUIDE.md)** · [En español](docs/GUIA.md)

1. Open **SC Deck** on the PC and go to **Connection**.
2. Scan the **QR code** with your tablet or phone. It must be on the **same WiFi network** as the PC.
3. "New device" shows up on the PC: click **Approve**.
4. In the panel's browser, use **Share › Add to Home Screen** to get it full screen.
5. Check **Key mapping**, then customize your Deck in **My Deck**. When you're done, click **Save and send to panels**.
6. Optional: turn on **Settings › Game telemetry**, and set up the signature reader in **Mining**.

The language is set in **Settings › Language**. Panels follow it, or you can let each tablet or phone use its own system language.

## Troubleshooting

| Problem | Fix |
|---|---|
| The panel won't connect | In Windows, the PC's network must be **Private**. Check the rule in **Settings › Windows › Create / repair rule**. Make sure both devices are on the same WiFi. |
| I tap a button and the game doesn't react | If a banner says Star Citizen runs **as administrator**, use **Restart as administrator**. Check in **Log** which key was sent, and in **Key mapping** that the action has a key. |
| A button says "Unassigned" | That action has no key in your controls. Assign one in the game, or capture a key in **Key mapping** or on the button. |
| Telemetry says "Waiting for the game…" | Use **Turn on telemetry** in **Settings › Game telemetry**, then close and reopen the RSI launcher and the game. |
| The signature reader doesn't read | Play in **borderless** window mode (fullscreen exclusive can't be captured), and in **Mining › Test now** check that the box fits the number. |
| The iPad or iPhone screen goes to sleep | Tap the panel once after opening it: that's what lets it keep the screen on. If it still sleeps, set **Auto-Lock** to *Never* while you play. |
| The home-screen icon shows the old logo | Remove the shortcut from the home screen and add it again. |
| I want to move my Deck to another PC | **Settings › Export** creates a `.scdeck` file. On the other PC use **Import**. |

## FAQ

**Is it free?** Yes, and it always will be. No ads, no account, no subscription.

**Can I get banned?** SC Deck simulates a keyboard and mouse, like Stream Deck or VoiceAttack. It only reads configuration and log files, the game's own local telemetry and, for the signature reader, a small part of the screen. It doesn't touch the game process or its memory. Use it as a button shortcut, not to automate gameplay.

**Does it work with iPad, Android, iPhone…?** Yes, with any device that has a modern browser.

**Where is my configuration saved?** In `%APPDATA%\cl.scdeck.app\`. Updates don't erase it.

---

## Credits

- Market data: [UEX](https://uexcorp.space) — the Star Citizen trade database kept up to date by its community, read through its [public API](https://uexcorp.space/api/documentation/). Thanks to everyone who reports prices there. SC Deck isn't affiliated with UEX.
- [Tabler Icons](https://tabler.io/icons) — Paweł Kuna — MIT
- [Game Icons](https://game-icons.net) — Lorc, Delapouite and contributors — CC BY 3.0
- Star Citizen icons drawn for SC Deck.
- Signature reader: [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) (PP-OCR models), [MNN](https://github.com/alibaba/MNN) and [ocr-rs](https://github.com/zibo-chen/rust-paddle-ocr) — Apache 2.0
- Fonts: Chakra Petch, Exo 2, Rajdhani, Saira Condensed, Lexend, Oxanium, Orbitron, Barlow Condensed, Titillium Web, Cinzel, Inter and JetBrains Mono (SIL Open Font License).

> SC Deck is a fan project, not affiliated with Cloud Imperium Games. Star Citizen® is a trademark of Cloud Imperium Rights LLC.
