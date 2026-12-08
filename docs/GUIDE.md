<p align="center">
  <img src="logo.svg" width="96" alt="SC Deck logo">
</p>

<h1 align="center">SC Deck: your first panel</h1>

<p align="center"><a href="GUIA.md">Leer en español</a></p>

In 15 minutes your tablet or phone will work as a Star Citizen button panel, with a mode you built yourself. Follow the steps in order. Each screenshot marks where to click with yellow numbers.

## What SC Deck is and what you need

SC Deck turns a tablet or phone into a touch button panel for Star Citizen, like a Stream Deck without buying anything. You tap a button on the tablet and the PC presses the key in the game. It's free and it runs only at home: no account, no cloud.

You need three things:

- **A PC with Windows 10 or 11**, where you play Star Citizen.
- **A tablet or phone** with a browser (iPad, Android, iPhone: any of them works).
- **Both on the same home WiFi.**

You don't install anything on the tablet: the panel opens in the browser.

## Step 1 · Install the app on your PC

1. Go to [Releases](https://github.com/tavomk/sc-deck/releases/latest) and download **SC-Deck_x.y.z_x64-setup.exe** (x.y.z is the version number).
2. Open it. Windows shows a blue warning that says "Windows protected your PC". That's normal: the app has no paid certificate. Click **More info**, then **Run anyway**. This only happens the first time.
3. Follow the installer to the end. It also creates the firewall permission so your tablet can connect.
4. Open **SC Deck**. You'll see a dark window with tabs at the top: Connection, Key mapping, My Deck, Mining, Log and Settings.

From now on the app updates itself when a new version comes out, and keeps everything you build.

## Step 2 · Connect your tablet

1. On the PC, open the **Connection** tab. There's a QR code there (1).
2. On the tablet, open the camera and point it at the QR. Tap the link that shows up: the panel opens in the browser.
3. The tablet appears in the PC's **Devices** list as "Waiting for approval". Click **Approve** (2). Only approved devices can send keys, so nobody else on your WiFi can use your PC.
4. To get it full screen, in the tablet's browser use **Share › Add to Home Screen**. You get an SC Deck icon, like an app.

![The Connection tab: the QR code (1) and the Approve button for the new device (2)](guide/en/01-connection.jpg)

If the tablet doesn't connect, check that it's on the same WiFi as the PC and that the Windows network is set to **Private**.

## Step 3 · Check your keys

You don't have to set up keys: SC Deck reads them from Star Citizen. If you changed a control in the game, the button uses your new key without you doing anything.

1. Open the **Key mapping** tab. Each row is a game action with its key.
2. Find an action by typing in the search box (1), for example "gear".
3. If an action says **Unassigned**, it has no key in your controls. Give it one in the game, or click **Capture** (2) and press the combination you want.

![Key mapping: the search box (1) and the Capture button to set your own key (2)](guide/en/02-key-mapping.jpg)

## Step 4 · Build your first mode in My Deck

A **mode** is a screen of buttons for one activity: Flight, Combat, Mining… SC Deck already comes with several. Here you'll make your own from scratch to learn how it works. Open the **My Deck** tab: your modes are on the left, the tablet preview in the middle, and the settings for whatever you select on the right.

### 4.1 Create a new mode

In the modes list, click **+ New mode**. Pick a template or, to start blank, **Custom** (1) under Ship.

![The New mode window: Custom (1) creates an empty mode](guide/en/03-new-mode.jpg)

### 4.2 Name it

On the right, in the **Mode** tab, type the name in **Name (EN)** (1), for example "My first mode". That name shows up as a tab at the top of the panel. In the preview, every box with a "＋" (2) is a free spot.

![The new mode: its name (1) and the free spots in the preview (2)](guide/en/04-name.jpg)

### 4.3 Add a button

Click any "＋" in the preview. The **Add here** menu opens: choose **Button** (1). You can also drag an item from the library on the left.

![The Add here menu: Button (1)](guide/en/05-add.jpg)

### 4.4 Tell it which key to send

With the button selected, go to the **Action** tab on the right.

1. Under **What it sends**, choose **SC action** (1): this way the button uses whatever key you have in the game.
2. Open the actions list and type part of the name, for example "gear". Choose **Landing gear** (2).

![Action tab: SC action (1) and searching for the action (2)](guide/en/06-action.jpg)

### 4.5 Choose how it works

Under **Type**, choose how the button behaves:

- **Tap**: one touch, one key press. For almost everything.
- **Hold**: keeps the key down while you touch it.
- **On / off** (1): for things you turn on and off, like the landing gear or the lights. The button shows a light (LED) when it's on.
- **Repeat**: sends the key again and again every so often.
- **Sequence**: several keys in a row with a single touch.

For the landing gear, choose **On / off**.

![The button with Type On / off (1) and the Landing gear action with its key N](guide/en/07-on-off.jpg)

### 4.6 Give it a name and an icon

In the **Look** tab, type the button's text in **Name (EN)** (1), for example "Gear". With **Browse all icons…** (2) you pick one of the almost 9,700 built-in icons, or upload your own. Color, style and size are right there too.

![Look tab: the button's name (1) and the icon browser (2)](guide/en/08-look.jpg)

### 4.7 Place it

In the **Position** tab you change its size in columns and rows (1). With **½ Half height** (2) the button takes half a row, great for buttons you press less. To move it, drag it in the preview.

![Position tab: width and height (1) and half height (2)](guide/en/09-position.jpg)

Repeat 4.3 to 4.7 for every button you want: lights, power, shields, starmap…

## Step 5 · Send it to your tablet and play

1. When you're done, click **Save and send to panels** (1), top right. The tablet updates itself within a second.
2. Made a mistake? The undo and redo arrows are right next to it, and **Discard** goes back to what you last saved.

![Save and send to panels (1)](guide/en/10-save.jpg)

On the tablet, your mode shows up as a new tab at the top. Open Star Citizen, get in your ship and tap **Gear**: the landing gear goes down and the button's LED turns on.

![The result: "My first mode" on a tablet and a phone](guide/en/11-result.jpg)

Two things to know while you play:

- SC Deck only sends keys when **Star Citizen is the active window**. If you tap a button while the PC's browser is in front, nothing happens (on purpose).
- If Star Citizen runs **as administrator**, SC Deck must too. If it doesn't, the app warns you with a banner at the top and a **Restart as administrator** button.

## Extras for later

With your first mode done, these are worth turning on next:

- **Game telemetry** (Settings): the LEDs show your ship's real state (gear, lights, power), the panel switches between Ship and On foot by itself, and you see food and water at the top. Turn it on with the **Read the game's real state** switch (1). If it asks, use **Turn on telemetry** and restart the RSI launcher and the game.
- **Mining** (Mining tab): mark the signature number on your screen once, and the panel tells you which ore it is, how many rocks and the rarity, with a sound for the ones you care about.
- **Themes** (Settings › Panel appearance): 15 themes, most of them inspired by ship manufacturers, or your own colors. Each mode can have its own theme.
- **When you tap a button** (Settings): a visual effect, a short sound and vibration on Android.
- **Backup** (Settings): **Export** saves your Deck to a .scdeck file to move it to another PC or share it.

![Settings › Game telemetry: the switch to read the real state (1)](guide/en/12-telemetry.jpg)

## If something doesn't work

| Problem | What to do |
| --- | --- |
| The tablet won't connect | Same WiFi on both. In Windows, the network must be **Private**. Check the rule in Settings › Windows › Create / repair rule. |
| I tap a button and the game doesn't react | Star Citizen must be the active window. If the administrator warning shows up, use **Restart as administrator**. **Log** shows which key was sent. |
| A button says "Unassigned" | That action has no key. Assign one in the game or capture one in **Key mapping**. |
| The LEDs don't follow the game | Turn on telemetry in Settings and restart the launcher and the game. |
| The iPad or iPhone goes to sleep | Tap the panel once after opening it. If it still sleeps, set **Auto-Lock** to Never while you play. |
| I want my Deck on another PC | Settings › **Export**, and on the other PC, **Import**. |

<p align="center"><a href="../README.md">← Back to the README</a></p>
