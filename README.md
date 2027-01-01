# Combo ReMapper 9.10

> ### We’re done waiting
>
> - About [1.3 billion people, 1 in 6](https://www.who.int/news-room/fact-sheets/detail/disability-and-health), live with a significant disability. We are not a niche.
> - Games demand several buttons at once, long holds and frantic mashing. My hands have cerebral palsy. Those demands shut me out.
> - Computers can already remap, toggle and repeat keys. Refusing us that is a choice.
> - Accessibility guidelines have asked for remappable controls for years. “Nobody knew” is no excuse.
>
> **They say it isn’t worth it. We are worth it, and we’re taking our games back without asking.**

<details>
<summary><strong>True version (swearing)</strong></summary>

> **Fuck “not worth it”. One in six people is not a rounding error, and we’re done begging.**

</details>

Combo ReMapper is a remapper for keyboard, mouse and controller input, built for people who have limited use of their hands. One key press can do what normally takes several keys, a held key or a burst of fast repeats. Every game or program gets its own profile, and a built-in cheat sheet reminds you what each key does.

It is a single AutoHotkey v2 script, and it also comes as a ready-to-run `Combo_ReMapper_9_10.exe`. It has no installer. The program speaks **English and Hungarian**, and you can add your own language.

> ## ⚠️ AI WARNING — PLEASE READ FIRST
> 
> **This software was written with AI.** The code was written by an AI (Claude, made by Anthropic). The author, Dani, had the idea, decided how the program should work, tested it on their own games and directed every change. The AI wrote the code.
> 
> We say this openly because many people don't want AI-made software, and that is a fair choice. If you would rather not use an AI project, please don't. There are no hard feelings.
> 
> **What that means for you:**
> 
> - **It has not been professionally reviewed or audited.** Treat it as a hobby project made for accessibility.
> - **It can have bugs**, including ones nobody has found yet. Some features were written without being run before release.
> - **You can read all of it.** It is one plain-text script. Read it, or have someone you trust read it, before you run it.
> - **Scan it with your own antivirus** like any download. Remapping tools can trigger false alarms.
> - **No warranty.** Use it at your own risk. Don't use it in online or competitive games, where it can get your account banned.
> - **If it breaks,** report it. Tray menu -> More -> *Copy diagnostics* gives the details to paste into an issue.

> ## ℹ️ JUST A FUN PROJECT
> 
> Combo ReMapper has two hidden colour themes, **Cyber Red** and **Cyber Yellow**. This is just a fun project. It is **not affiliated with, sponsored by or endorsed by any company or brand**. See [Hidden themes](#hidden-themes).

**Language / Nyelv:** English (this part) | [Magyar](#combo-remapper-910--magyar)

### Watch the demos

**[Demo playlist on YouTube](https://youtube.com/playlist?list=PLdhGZ74KtEfI)**: videos of the program in use. Watching a demo first is the quickest way to see what it does.

---

## Contents

1. [Demo videos](#watch-the-demos)
2. [What it does](#what-it-does)
3. [Who it is for](#who-it-is-for)
4. [What you need](#what-you-need)
5. [Quick start](#quick-start)
6. [How it works](#how-it-works)
7. [Modes](#modes)
8. [Combo words](#combo-words)
9. [Combo recipes](#combo-recipes)
10. [Profiles, pages and the cheat sheet](#profiles-pages-and-the-cheat-sheet)
11. [The setup wizard](#the-setup-wizard)
12. [Settings and customization](#settings-and-customization)
13. [Auto-start with Windows](#auto-start-with-windows)
14. [Languages](#languages)
15. [Quick time events](#quick-time-events)
16. [Accessibility tools](#accessibility-tools)
17. [Game compatibility](#game-compatibility) (including emulators)
18. [Default hotkeys](#default-hotkeys)
19. [Safety](#safety)
20. [Troubleshooting](#troubleshooting)
21. [Files the program uses](#files-the-program-uses)
22. [Hidden themes](#hidden-themes)
23. [What's new](#whats-new)
24. [About](#about)

---

## What it does

Combo ReMapper sits between your input and the game. You press a **trigger** (a key, a mouse button or a controller button) and the program sends a **combo** for you. A combo can be as simple as one key or as long as a timed sequence of keys, clicks and mouse moves.

With it you can:

- **Replace key combinations with one key.** Shift and Space together, Ctrl and C, a dodge or a roll: one press.
- **Replace holding a key with a switch.** Press once to start walking or holding Shift, press again to stop.
- **Replace button-mashing and rapid clicking.** Press once to start a fast repeat, press again to stop.
- **Get more actions out of fewer keys.** A key can do one thing on a tap and another on a hold or a double tap, and pages let one key set stand in for several.
- **Run short sequences.** Keys, waits, clicks, scrolling and smooth mouse movement in a single combo.
- **Use a controller as a keyboard and mouse.** Buttons, the d-pad and sticks can trigger combos, and a stick can move the mouse.
- **Remember your keys.** A cheat sheet lists every key of a profile, and the setup wizard can build a first profile for you.

## Who it is for

Combo ReMapper is made for people who find standard keyboard, mouse and controller layouts hard to use, including:

- people who play with **one hand** (left or right) or only a few reachable keys;
- people with **limited hand or finger movement, tremor, pain or fatigue**, who benefit from fewer presses and less holding;
- people who find **key combinations**, holding several keys, or rapid pressing difficult or tiring;
- **carers, therapists and accessibility groups** who help set a game up for someone else;
- anyone who wants **fewer chorded keys** and more comfortable controls in a single-player game or an everyday program.

The program was written by a handicapped player for exactly this use, and every feature is meant to lower the physical effort of playing.

**What it is not for.** It is not meant for online or competitive games, where automation can break the rules and get accounts banned. See [Game compatibility](#game-compatibility).

---

## What you need

- Windows 10 or 11.
- [AutoHotkey v2](https://www.autohotkey.com/) (v2 only, not v1).
- The script `Combo_ReMapper_9_10.ahk`, **or** the compiled `Combo_ReMapper_9_10.exe`, which does not need AutoHotkey installed.

### The .exe

Double-click `Combo_ReMapper_9_10.exe`. It contains the same script as the `.ahk` file. Keep it in its own folder, next to the `profiles` folder.

Antivirus programs often flag compiled AutoHotkey files, and this one is not signed, so Windows may show a warning. If you are not sure, use the `.ahk` file, which you can read.

To compile it yourself, open **Ahk2Exe** (installed with AutoHotkey), choose `Combo_ReMapper_9_10.ahk` as the source, choose a 64-bit v2 base file and press **Convert**.

Run it as Administrator (the default) if the game runs as administrator.

## Quick start

1. Install AutoHotkey v2 (skip this if you use the `.exe`).
2. Put `Combo_ReMapper_9_10.exe` or `Combo_ReMapper_9_10.ahk` in its own folder and double-click it. A tray icon appears.
3. On the very first start you pick your **language** (English, Magyar, or any language file in the `lang` folder). Then a welcome window offers the **setup wizard**. Press *Open the wizard*.
4. Answer the questions: which hand you use, a profile name, which program is the game, which keys the game already uses, and what you want one key to do.
5. Press **Create profile**, read the summary, and confirm.
6. Start the game, press **F1** to see your keys, and play. **F2** (left hand) or **F8** (right hand) turns everything off and on.

To use a ready-made profile, copy its `.ini` file into the `profiles` folder next to the script, then pick it in the main window or from **tray icon -> Switch profile**.

To use the program in Hungarian, see [Languages](#languages).

## How it works

Each row in the main window is:

> **Trigger** → **Combo**, with a **Mode**

When you press the trigger, the program sends the combo to the game. Rows only react while the **Target program** is in front. Leave the target empty (or `(any)`) to react in every window.

| Part | What it is |
| --- | --- |
| **Trigger** | The key or mouse button you press. The **Set** button next to it listens for your next key press and fills it in. |
| **Combo** | What the program sends, as comma-separated words (see [Combo words](#combo-words)). The **Auto** button records the keys you press into the combo. |
| **Mode** | How the trigger behaves (see [Modes](#modes)). |
| **On** | The checkbox that switches a single row on or off. |

Right-click a row for more tools: test-fire it, set the repeat interval, insert mouse actions, duplicate or clear it.

While the remapper is switched **off** (panic key), your keys are not caught at all: every key goes straight to the game or program and works exactly as normal. See [Safety](#safety).

## Modes

| Mode | What it does |
| --- | --- |
| **Hold** | Sends the combo while you hold the trigger, and lets go when you release. |
| **Toggle** | Press once to hold the keys down, press again to let go. While it is on, the keys are pressed again every 0.3 seconds so they stay held through loading screens (see [Toggle keep-alive](#toggle-keep-alive)). |
| **Press** | One quick press of the combo each time. |
| **Turbo** | Repeats the combo quickly while you hold the trigger. |
| **TapHold** | A quick tap sends the first key, holding sends the second. |
| **DblTap** | Two quick presses (within 0.35 seconds) send the combo. |
| **TglTurbo** | Press once and the combo repeats by itself, press again to stop. Good for auto-click and auto-mash. |

### Toggle keep-alive

A Toggle row presses its keys down once. Some games clear their input when a level loads or a cut-scene plays, and then ignore the key even though Windows still sees it held. From 9.9, while a Toggle is on, the program presses the keys again every 300 ms. A real keyboard does the same when you hold a key down. When the game window changes size or position, it also lets go and presses again once. Mouse buttons are only pressed again in that case, so no extra clicks are sent.

- Change the time in **Advanced Settings -> Toggle refresh (ms)**. 0 switches it off. It is saved with each profile.
- A custom mode can set its own time and style (see below).

### Custom modes

Every `.ini` file in the `modes` folder next to the script adds one mode to the Mode drop-down. A custom mode runs on one of the built-in engines and changes its settings, so you never edit the script. Open the folder with **tray icon -> More -> Open modes folder**, and restart the program after you add or change a file. The first start creates the folder with three examples and a `_README.txt`.

```ini
Name=Slow double-tap
Name_hu=Lassú dupla koppintás
Engine=doubletap
DoubleMs=700
```

| Key | Meaning |
| --- | --- |
| `Name` | The name in the drop-down (required). `Name_hu` is the Hungarian name. |
| `Engine` | `hold`, `toggle`, `press`, `turbo`, `taphold`, `doubletap` or `autoturbo` (required). |
| `TapMs` | TapHold: a press released within this many ms is a tap (default 250). |
| `DoubleMs` | DblTap: the time allowed between the two presses (default 350). |
| `TurboMs` | Turbo and TglTurbo: the default repeat interval (default 60). |
| `KeepMs` | Toggle: how often the held keys are sent again, in ms. 0 = never. Left out = use the profile setting. |
| `KeepStyle` | Toggle: `repeat` (send the key-down again, the default) or `repress` (let go and press again). |
| `Id` | A short id of letters, digits, `-` and `_`. The file name is used if you leave it out. |
| `Info` | A note for yourself. |
| `Enabled=0` | Switches the file off without deleting it. |

Save the file as UTF-8. Lines that start with `;` are comments. A profile remembers a custom mode by its id and keeps the built-in engine as a fallback, so a profile shared with someone who does not have your file still works with the normal timing. You can share a mode by sending its `.ini` file.

## Combo words

Separate words with commas.

| Word | Meaning |
| --- | --- |
| `w`, `shift`, `space`, `f5` | Keys by name |
| `d150` or `150` | Wait 150 milliseconds (a single digit is a real key) |
| `mlc` `mrc` `mmc` | Left, right and middle click |
| `mdc` | Double click |
| `mdown` `mup` | Hold and release the left button |
| `mwd5` `mwu5` | Scroll down or up 5 notches |
| `m10,-5` | Move the mouse 10 right and 5 up (relative) |
| `mx400,300` | Move the mouse to screen position 400,300 |
| `mm200,0,500` | Smooth move: 200 px right over 500 ms |
| `mshake12,600` | Camera shake up to 12 px for 600 ms |
| `mwave0,30,600,15` | Waggle up and down 30 px every 15 ms for 600 ms |
| `mh300,0` | Steady move of 300 px per second while a Hold row is held or a Toggle row is on |
| `down:q` `up:q` | Hold a key (or a mouse button such as `lbutton`) across several steps, then let go |
| `burst:x,30,40` | Press `x` 30 times, 40 ms apart (a one-key button mash) |
| `alt:x/c,30,40` | Alternate `x` and `c` 30 times (a left/right mash) |
| `hold:x,800` | Hold `x` for 800 ms, then let go |

`burst`, `alt` and `hold` work in the Press, Turbo, TglTurbo and DblTap modes.

## Combo recipes

Copy these into the combo box.

| I want | Combo |
| --- | --- |
| Shift and Space together | `down:lshift,d30,space,d40,up:lshift` |
| Hold a key for half a second | `down:e,d500,up:e` |
| Tap a key three times | `e,d60,e,d60,e` |
| Double click | `mdc` |
| Hold right click for 1 second | `down:rbutton,d1000,up:rbutton` |
| Ctrl and scroll (zoom) | `down:lctrl,mwd1,up:lctrl` |
| Copy / paste | `down:lctrl,c,up:lctrl` / `down:lctrl,v,up:lctrl` |
| Alt and Tab | `down:lalt,tab,d100,up:lalt` |
| Scroll, then click | `mwd3,d50,mlc` |
| Walk forward, then turn | `down:w,d1000,down:a,d200,up:a,up:w` |
| Drag with the mouse | `mx400,300,mdown,d50,mm200,0,500,mup` |
| Hold a key and wiggle the mouse | `down:lctrl,mwave0,30,600,15` |
| Hold a key and use the wheel | `down:q,mwd2,d40,mwu2,d40` |
| Auto-click | row mode **TglTurbo**, combo `mlc`, interval 20 |
| Auto-mash a key | row mode **TglTurbo**, combo `e`, interval 20 |
| Walk forever | row mode **Toggle**, combo `w` |

## Profiles, pages and the cheat sheet

**Profiles.** A profile is one set of rows plus its settings, saved as an `.ini` file in the `profiles` folder. Switch from the main window or the tray menu. **Auto-switch Profile by Game** changes profile for you when you switch to a game whose profile has that target program. **Export Profile** copies a profile to the clipboard and **Import** brings it back.

**Pages.** Each page is a profile. In **Settings -> Pages...** add profiles in the order you want, then choose a **Next-page key** and an optional **Previous-page key**. After the last page, Next goes back to the first. Held keys are let go on every switch. The status box and cheat sheet show which page you are on, such as "Page 2 of 4".

**Cheat sheet.** Set a cheat-sheet key in the same window (F1 in the ready-made profiles).

- First press: every key of the profile, and of all its pages, with a plain-language note on each.
- Second press: the same list with the exact combo each key sends.
- Third press: closes it.

Long lists are split into columns so everything fits. Rows get their notes from a `Note=` line in the profile file.

### Backups, library and updates

All of these are also in one place: **Settings -> Updates, library and backups...**

- **Backups.** Before a profile file is overwritten, the old version is copied to `profiles\_backups`. The newest 15 of each profile are kept. Tray icon -> More -> **Restore earlier version of this profile...** lists them with date, time and row count. The current version is saved first, so a restore can be undone.
- **Record combo with timing.** Tick **Auto also records timing** (next to **+ Add Combo**), press a row's **Auto** button, do the action, and press Esc. Keys and the left, right and middle mouse buttons are recorded together with the waits between them. While recording, your keys and clicks are not sent to the game or the program, and the row keys stay switched off. A quick press becomes one word (`e`, `mlc`). A longer press becomes `down:` and `up:` with a wait, such as `down:e,d500,up:e`. It records up to 300 events or 30 seconds, and not mouse movement (use the Insert Mouse Move items for that). Check the result and press **Apply**.
- **Profile library.** Tray icon -> More -> **Profile library...** lists the profiles in the `profiles` folder of the project on GitHub. Pick one and press **Import**. It is saved as a new profile (an existing profile is never overwritten) and opened. Profiles are plain text, so read one before you use it.
- **Update check.** About 15 seconds after start, at most once a day, the program asks GitHub for the newest release. If there is a newer version, you get a Windows notice and a line in the status box, never a pop-up window in the middle of a game. Nothing about you or your profiles is sent. Switch it off with tray icon -> More -> **Check for updates at start**, or check by hand with **Check for updates now**.
- **Network on/off switch.** **Settings -> Updates, library and backups... -> Allow network features** (also in the tray menu under More). Untick it and the program never opens a network connection: no update check and no profile library. These two are the only network features the program has.
- **Your own source.** Tray icon -> More -> **Update and library source...** points the update check and the profile library at another GitHub project (a fork, or a library of your own). Type it as `owner/name`, then the library folder inside it. Leave a box empty to go back to the default (`onehandmade/combo_remapper` and `profiles`). Only GitHub projects are accepted on purpose. The choice is saved in `remapper_global.ini`.

## The setup wizard

Open it from **tray icon -> Setup wizard...**. It builds a ready profile:

1. Pick your hand. It then chooses keys that hand reaches easily: for the left hand F, G, X, T, B and the number keys; for the right hand J, K, L, U, I, O, H, N, M and the number pad.
2. Name the profile and pick the game program from the list of open programs.
3. List the keys the game already uses. The wizard never takes those.
4. Tick what you want one key to do: walk forward, auto-click, auto-press a key, hold Shift, hold Ctrl, or Shift + Space together.

The **What does everything do?** button explains every question and button, and each box has a hover tip. Before saving, it shows exactly what it will make and asks you to confirm.

## Settings and customization

Open **Settings** from the tray icon.

| Where | What you can change |
| --- | --- |
| **Settings** | Input mode, language, startup (**Auto-Start with Windows Startup** applies at once and starts the program at logon, with administrator rights and no UAC prompt when it can) and display options, the scroll-click key and the Y-axis lock key. (The panic key is in the main window.) |
| **Settings -> Pages...** | Next-page key, previous-page key, the list of pages, and the cheat-sheet key. |
| **Settings -> Controller...** | Controller type and stick settings. The controller is off by default. |
| **Settings -> Accessibility tools...** | Window key, tremor filter, keyboard mouse and one-button control (see [Accessibility tools](#accessibility-tools)). |
| **Settings -> Borderless window...** | Make a game window borderless (see [Borderless window](#borderless-window)). |
| **Settings -> Customize...** | Status box: text size, see-through level, background color, and whether it shows the row's name when a row fires (and for how long). Cheat sheet: text size, how long it stays up, colors, position. |
| **Advanced Settings** | Key and mouse timing, **Auto-detect (sec)** (how long Auto, Set and Bind listen, 3 to 120), **Toggle refresh (ms)** (see [Toggle keep-alive](#toggle-keep-alive)), "let go of everything when the game loses focus", Run as Administrator, writing the log file, and colors and theme. |

Input modes (**Game**, **Classic**, **Hybrid**) change how keys are sent. If a game ignores the keys, try another mode (also in the tray menu).

Hover over a setting in the Settings window for a short explanation. **Help...** in the tray menu has the full reference inside the program.

## Borderless window

Removes the title bar and frame from a game's window and stretches it over the screen.

1. Start the game. If it is in exclusive fullscreen, set it to **windowed** in the game's video settings.
2. Open **Settings -> Borderless window...** and pick the game from the list of running programs.
3. Tick **Borderless game window**, choose the size (whole screen, taskbar visible, or the game's own size centered) and the monitor, then press **Apply**.
4. Go back to the game. The change happens about a second after no Combo ReMapper window is in front.

The tray menu item **Borderless game window** switches it on and off. The choice is saved per profile. The game picked here does **not** limit where your combos work (that is the **Target program**).

A window that already has no frame is left as it is, and some games redraw at the wrong size. Untick the option or exit the program to get the normal window back.

## Auto-start with Windows

This section explains in detail what the **Auto-Start with Windows Startup** check box does, how to check it, and what to do when it does not work.

### Turning it on and off

Open **Settings** (tray icon -> Settings) and tick **Auto-Start with Windows Startup** in the *Startup, display and input* group. It works at once. You do not have to press *Save Settings*. A short notice tells you how it was set up (see below). Unticking the box removes everything it made.

### The two ways it can start

The program tries the better way first and falls back to the second one. Only one of them is active at a time.

|  | **1. Scheduled task** (preferred) | **2. Start-up entry** (fallback) |
| --- | --- | --- |
| **When it is used** | When the program is running as administrator (the default) and Windows lets it create the task. | When the task cannot be made, for example when the program is not running as administrator. |
| **What it makes** | A task named `ComboReMapper_AutoStart` in Windows Task Scheduler. | A value named `AHK_ComboRemapper` under `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`. |
| **Starts** | About 5 seconds after **you** log on. | When you log on. |
| **Rights** | The highest rights, so **no UAC prompt** at each start. | Normal rights first. The program then asks for administrator rights itself, so Windows may show a UAC prompt at every start. If you never see or accept it, the program does not start. |
| **Notice you see** | *Auto-start is on (starts at logon with administrator rights).* | *Auto-start is on (Windows may ask for administrator rights at each start).* |

If neither can be made you see *Auto-start could not be set* and the box unticks itself.

### What the scheduled task contains

The task is written from an XML file, so it avoids the limits that a plain task has:

- It starts at logon of the current user only, with the highest available rights.
- It runs `AutoHotkey` with the full path of the script and the word `/autostart`, and the script's folder as the working folder. (A compiled copy is started directly.)
- It **does start on battery** and does not stop when the laptop goes onto battery.
- It has **no time limit** (a plain task is stopped after 3 days).
- If a copy is already running, a second one is not started.
- If the start was missed, it starts as soon as it can.

### What happens at logon

1. Windows starts the program with `/autostart`.
2. The program opens the profile you used last. If that profile no longer exists, it opens the first profile it finds. With **Auto-switch Profile by Game** it changes profile when you start a game.
3. The log (`combo_remapper.log`) gets a *Started* line that ends with *started by Windows auto-start*. This is how you can tell that Windows really started it.

### Things to know

- **The path is stored.** The task and the entry remember where the script and AutoHotkey were when you ticked the box. If you move or rename the script, move it to another drive, or reinstall AutoHotkey to a different place, untick the box and tick it again.
- **Keep the script on a drive that is there at logon.** A USB stick or a network drive may not be ready yet.
- **It is per Windows user.** Other users on the same PC are not affected.
- **Locked-down PCs.** A work or school computer may not allow tasks or start-up entries, and some antivirus programs block `schtasks.exe`. Then you get the notice that it could not be set.
- **It does not change your games.** The program starts and waits. Rows only react while the **Target program** is in front.

### How to check it yourself

| Where | What to look for |
| --- | --- |
| **The notice** | Which of the three messages appeared when you ticked the box. |
| **The log** (tray menu -> More -> **Open log file**) | Lines that start with *Auto-start:*. They say *scheduled task created for ...*, or *the scheduled task could not be created (code ...)* followed by Windows' own error text, or *start-up entry written*, or *nothing could be written*. After a restart, look for *started by Windows auto-start*. |
| **Task Scheduler** (press the Windows key, type `Task Scheduler`) | Open *Task Scheduler Library* and look for `ComboReMapper_AutoStart`. Right-click it and choose *Run* to test it without restarting. |
| **Task Manager -> Startup apps** | Only for the fallback way: an entry for AutoHotkey should be listed and *Enabled*. |

### If it does not start

1. Tick the box again and read the notice.
2. Open the log and read the *Auto-start:* lines. If it says the task could not be created, copy those lines.
3. Make sure the program was running as **administrator** when you ticked the box (it asks for it by default). Without that it can only use the fallback way.
4. Check that the script is still at the same path and that AutoHotkey v2 is installed.
5. Restart Windows and check the log for *started by Windows auto-start*.
6. If it is still not working, send the *Auto-start:* lines and the notice you saw in an issue.

## Languages

The program comes in **English** and **Magyar (Hungarian)**. This includes the menus, windows, hover tips, the Help window, the wizard, the mode names and the About window. You can add as many more languages as you like.

- Pick the language in **Settings** (the Language drop-down) or from the **tray menu** (More -> Language). The program offers to restart so the new language applies everywhere.
- **Make your own language.** In Settings press **Export template**. This writes `lang\template.po` with every English text in the program. Translate it (each `msgid` is the English text, each `msgstr` is your translation), and put `# Language: Your language name` on a comment line at the top. Leave a `msgstr` empty to keep the English text.
- **Add language files.** In Settings press **Add language file...** (also in the tray menu under Language), and pick one or **several** `.po` files at once. They are copied into the `lang` folder and appear in the language list straight away. The program then offers to switch to the language and restart. You can also copy `.po` files into the `lang` folder yourself (press **Open folder** to find it), for example `lang\de.po`.
- Every `.po` file in the `lang` folder is its own language, so people can share files and you can keep as many as you want. If a file has the same name as a built-in language, it overrides that language's texts.
- Share your translation by opening an issue or a pull request, and it can be added to the program.

## Quick time events

Quick time events (timed button prompts) are hard when you need fast, exact presses. These helpers make them easier without reading the screen. Use one key per button and press only the key for the button the prompt shows, because a wrong button can end some mini-games.

| Prompt | Row mode | Combo | What happens |
| --- | --- | --- | --- |
| Mash a button | **Press** | `burst:x,30,40` | One press sends 30 presses of `x`, 40 ms apart (about 1.2 seconds), then stops |
| Mash left and right | **Press** | `alt:x/c,30,40` | One press alternates `x` and `c` 30 times |
| Hold a button | **Press** | `hold:x,1000` | One press holds `x` for 1 second, then lets go |
| Mash for as long as it takes | **TglTurbo** | `x` | Press once to start, press again to stop |
| Mash while you hold the key | **Turbo** | `x` | Repeats only while you hold the trigger |

- The **panic key** stops a burst at once.
- The setup wizard can make these rows for you (tick the mash, alternate and hold options).
- A ready-made profile, `QTE helper (RPCS3 face buttons)`, comes with the program: the four face buttons on the keys 1 to 4, plus an alternate mash, a hold and two keep-mashing keys. Copy its `.ini` file into the `profiles` folder. It uses the PlayStation-style layout of V, X, B and C from the RPCS3 emulator; change the letters to match your game.
- Burst length and speed are in the combo: change `30` (how many) and `40` (milliseconds apart).

## Accessibility tools

Open **Settings -> Accessibility tools...** (or the tray menu). The settings are kept for the whole program, not per profile.

### Edit while in the game

Press the **window key** (default `F12`) to bring the Combo ReMapper window in front of the game, and press it again to hide it and return to the game. Double-clicking the tray icon does the same.

- While the window is in front, the row keys are switched off, so you can type into the boxes without anything firing. They switch back on when you return to the game.
- The game must run in windowed or borderless mode. A game in exclusive fullscreen can hide any window.
- Switching away from the game also lets go of held keys and toggles, so nothing stays stuck while you edit (this is the focus-loss safety setting, and it needs a Target program).
- Closing the window with the X still exits the program. Use the window key to hide it instead.

### Tremor filter

Helps if your hand shakes or you press keys by accident.

- **Ignore a repeat press within (ms).** After a press is accepted, another press of the same trigger inside this time is ignored. Try 150 to 400. 0 is off.
- **Key must be held for (ms).** A press only counts if you keep the key down this long. 0 is off.

It does not apply to **DblTap** rows, because those need two quick presses.

### Keyboard mouse

Moves the cursor and clicks with the keyboard, for when using a mouse is hard. Turn it on and off with its own key (default `F11`) or the tray menu item **More -> Keyboard mouse on / off**.

| Action | Default key |
| --- | --- |
| Move up / left / down / right | `E` / `S` / `D` / `F` |
| Left / right / middle click | `Q` / `W` / `R` |
| Scroll up / down | `T` / `G` |

- You can hold a click key to drag.
- The cursor speeds up the longer you hold a movement key (switch this off in the window). **Speed** is in pixels per second.
- The keys only act while the keyboard mouse is ON. The **panic key** turns it off at once.
- Change any key with its **Bind** button. A key left empty is not used.

### One-button control

One key steps through your actions, so a single switch or button is enough.

1. Press the switch key. A list of this profile's actions appears on screen.
2. **Automatic mode:** the highlight moves down the list by itself. Press the key when the action you want is highlighted. **Step mode:** tap the key to move to the next action, hold it for about 0.7 seconds to choose.
3. The chosen action runs as if you had pressed its own key.

It works best with **Press**, **Toggle** and **TglTurbo** rows. The list shows each row's note, then its mode. It closes by itself if nothing is chosen. Set the speed in milliseconds per step. Tray menu item: **One-button control menu**.

### Row notes

Right-click a row and choose **Edit Row Note...** to give it a plain-language name, such as "Walk forward". Notes appear in the cheat sheet, in one-button control and in the status box: when a row fires, the status box flashes its note (with ON or OFF for toggles and auto-repeats). A row without a note shows the usual message, such as the key and what it sends. You can switch that off or change how long it shows in **Settings -> Customize...**. Press **Apply** to save the profile.

## Game compatibility

Combo ReMapper works by sending input to the game, the same way a keyboard or mouse does. Whether a game accepts it depends on the game and, for online games, on its anti-cheat.

### Compatibility list

Games and programs the author has used it with:

| Game / platform | Status | Notes |
| --- | --- | --- |
| PCSX2 emulator | ✅ Working | Fully compatible |
| GTA San Andreas | ✅ Working | Fully compatible |
| No More Heroes | ✅ Working | Fully compatible |
| VRChat | ✅ Working | Fully compatible |
| My Hero Ultra Rumble | ✅ Working | Fully compatible |
| Lollipop Chainsaw RePop | ✅ Working | Fully compatible |

This list comes from the author's own use. Test your own game before you rely on it.

### Emulators and console games

Emulators run on your computer and read the keyboard, mouse and controllers like any other program, so Combo ReMapper can control them in the same way. This is how it is used with PCSX2 (see the list above).

- **Controller layouts.** The program has a **PS4 pad** setting and a starter profile that maps a PS4 pad to keyboard and mouse. Switch it on in **Settings -> Controller...** (it is off by default).
- **Use the emulator's own controls first.** Most emulators have a built-in key and controller mapping screen. Use Combo ReMapper for what that screen can't do: turn a combo into one key, hold something for you, or repeat fast.
- **Only the emulators listed above have been tested.** PS4 emulators and other newer emulators haven't been tested yet, so test yours and expect to adjust the **Target program** name and the **input mode**.
- **Games you own.** Use it only with games and emulators you are allowed to use, and follow the rules of the emulator and the game.

### Anti-cheat

Input scripts are treated differently by every game's anti-cheat, and some games ban remapping tools even when they are used for accessibility.

- Many indie games, older titles and games without anti-cheat are usually fine.
- Games with Easy Anti-Cheat, BattlEye or kernel-mode anti-cheat may detect the script.
- Competitive online games such as Valorant, Apex Legends, Fortnite and PUBG typically ban all input remapping.

Before you use it with a new game:

1. Check whether the game officially supports accessibility remapping tools.
2. Read the game's anti-cheat policy.
3. Test on a non-ranked or non-competitive account if you can.
4. Ask the accessibility community about that title.

### If a game ignores the keys

- Try another **input mode** (Game, Classic or Hybrid) in Settings or the tray menu (More -> Input mode).
- Run the program as **Administrator** if the game or emulator runs as administrator.
- Raise **Extra press time** in Settings if short taps are missed.
- Check that the **Target program** name is the game's real program name.

## Default hotkeys

| Hotkey | Action |
| --- | --- |
| `F6` | Toggle the Y-axis mouse lock |
| `F7` | Show or hide the status box |
| `F8` | Panic: turn the remapper off and on, and let go of every held key |

You can change all three in Settings. The ready-made left-hand profiles use `F2` for panic and `F1` for the cheat sheet.

While the remapper is **off**, only the panic key, the status-box key (`F7`) and the window key (`F12`) still react. Every other key, including `F6`, the cheat-sheet key, the page keys and the keyboard-mouse keys, is free and goes to the game as normal.

**The status box** (F7 shows or hides it) shows *REMAPPER: ACTIVE* or *REMAPPER: DISABLED*. Under that line it lists everything that is running by itself, one line each: a dot (●) for a Toggle row that is on, and a double arrow (») for a Turbo or TglTurbo row that is repeating. Each line shows the row's note, or the key and what it sends if it has no note. When a row fires, the box also flashes its name for a moment. You can switch the list off in **Settings -> Customize...** (*List running toggles and turbos in the status box*).

---

## Safety

- **Panic key.** Turns the whole remapper off and on at once and lets go of every held key. Default F8, and F2 in the ready-made left-hand profiles. It can't be left blank.
- **Off means off.** While the remapper is off, none of your keys are caught: every trigger key, the scroll-click key, the Y-axis lock key, the page and cheat-sheet keys and the keyboard-mouse and one-button keys go straight to the game or program like on a normal keyboard. Only the panic key, the status-box key and the window key stay active so you can switch back on. If the Y-axis lock was on, it is let go. (In 9.7 and earlier the keys were still caught and thrown away, so they looked locked.)
- **Focus-loss release.** When you switch away from the game (Alt+Tab, crash, minimize), held keys, toggles and auto-repeats are stopped so nothing stays stuck. This needs a Target program, and you can switch it off in Advanced Settings.
- **Stuck-modifier release.** If Windows thinks Ctrl, Shift, Alt or the middle mouse button is down while your fingers are not on it and the program is holding nothing, the program lets it go after a short moment and writes a line to the log. A stuck Ctrl or middle button is what makes a normal click open a link in a new tab.
- **Exit.** Closing the program lets go of every key it was holding.
- **Check combos** (tray menu, More) looks for typos and mistakes in your rows.
- **Single-player use.** Don't use it in online or competitive games.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| The program does nothing, or only shows a tray icon (often on another computer) | 1. Make sure it is **AutoHotkey v2** (not v1) and that the script is in a normal folder, not inside a zip. 2. Accept the Windows prompt (UAC) when it asks for administrator rights; if you can't, start it with `/noadmin` or set `RunAsAdmin=0` in `remapper_global.ini`. 3. If a *startup problem* window appears, send its text. 4. Check that your antivirus has not blocked it. |
| Keys do nothing in the game | Check the **Target program** name in Task Manager, run the program as Administrator, or try another input mode. |
| A key does nothing at all | Another row, the panic key or another hotkey may already use it. **Check Combos** will tell you. |
| Keys still seem blocked after turning the remapper off | Update to 9.8 or newer. In 9.7 and earlier the keys were still caught while the remapper was off. If it still happens in 9.8, check the status box says *REMAPPER: DISABLED*, then use tray menu -> More -> **Copy diagnostics** and paste the result in an issue. |
| A toggle stops working after a loading screen or cut-scene | Update to 9.9 or newer. A toggle now presses its keys again every 0.3 seconds. If the game still ignores it, lower **Toggle refresh (ms)** in Advanced Settings, or use a custom mode with `KeepStyle=repress` (see [Custom modes](#custom-modes)). |
| Timed prompts or short taps are missed | Raise **Extra press time** in Settings. |
| A held key got stuck | Press the panic key. |
| A normal left click opens links in a new tab (for example in Chrome) | A Ctrl, Shift or middle button is probably stuck. Press the panic key. Since version 9.6 the program also lets go of stuck modifiers by itself after a moment. If it still happens, use tray menu -> More -> **Copy diagnostics** while it is happening and paste the result in an issue. |
| The program does not start with Windows | Tick **Auto-Start with Windows Startup** in Settings (it applies at once and tells you which way it was set). Then open tray menu -> More -> **Open log file** and look for lines that start with "Auto-start:". After a restart the log should contain "started by Windows auto-start". You can also open Task Scheduler and look for `ComboReMapper_AutoStart`. If the log says the scheduled task could not be created, send those lines in an issue. |
| The wizard doesn't appear | Open it from the tray menu. It stops appearing at start after you press **Don't ask again**. |
| The program is in the wrong language | Pick the language in Settings or the tray menu. |
| Something broke | Tray menu -> More -> **Copy diagnostics**, then paste the result when you ask for help. |

The program writes errors and what fired to `combo_remapper.log` next to the script (switch this on or off in Advanced Settings). Tray menu -> More -> **Open log file** shows it.

## Files the program uses

| File or folder | Purpose |
| --- | --- |
| `Combo_ReMapper_9_10.ahk` | The program. |
| `Combo_ReMapper_9_10.exe` | The same program, compiled. |
| `profiles\` | One `.ini` file per profile or page. |
| `lang\` | Extra languages as `.po` files, and the exported template. |
| `profiles\_backups\` | Earlier versions of your profiles (see [Backups, library and updates](#backups-library-and-updates)). |
| `modes\` | Custom modes, one `.ini` file each (see [Custom modes](#custom-modes)). |
| `remapper_global.ini` | Program-wide settings such as the language, the look, Run as Administrator and logging. |
| `combo_remapper.log` | Errors and what fired. Starts a new file after about 250 KB. |

If the script's own folder can't be written to (for example Program Files, or a protected folder), the program keeps these files in `%AppData%\ComboReMapper` instead and copies your existing profiles there.

## Hidden themes

Combo ReMapper has two secret colour themes. Each one is unlocked by winning a small on-screen puzzle, the **cyber deck**. It only needs the mouse, and nothing has to be held down.

| Theme | Look | How to unlock it |
| --- | --- | --- |
| **Cyber Red** | Near-black background, warm off-white text, red, orange and blue accents | Open **Settings** and click the ⚡ at the bottom left. Win a 5-step pattern. |
| **Cyber Yellow** | Dark violet background, neon yellow text, cyan and pink accents | Open **Advanced Settings** and click the ◈ next to **Done**. Win a 6-step pattern. |

**The cyber deck.** A small window opens with four large buttons. They light up in a random pattern while it says WATCH. When it says REPEAT, click the same buttons in the same order. A wrong button gives ACCESS DENIED and a new pattern, and **REPLAY** shows the pattern again. When you win, a short boot animation plays and the theme turns on. After that the theme stays in the theme list of the main window, even after a restart.

While a cyber theme is on, the status box reads *CYBER MODE: ON* or *CYBER MODE: OFF*, in the theme's colors, and the labels flash for a split second every few seconds.

> **Just a fun project.** The themes are not affiliated with, sponsored by or endorsed by any company or brand.

## What's new

### 9.10

- **New: borderless game window**, with its own game, size and monitor choice. See [Borderless window](#borderless-window).

### 9.9

- **New: profile backups.** Every profile is copied before it is overwritten, and you can restore an earlier version.
- **New: record a combo with timing.** Tick Auto also records timing, then press a row's Auto button
- **New: profile library.** Import ready-made profiles from the project on GitHub.
- **New: update check.** Once a day the program looks for a newer release. You can switch it off. See [Backups, library and updates](#backups-library-and-updates).
- **New: your own update and library source** (any GitHub project), and a `CODE_DOCUMENTATION.txt` file that explains how the script is built.
- **Fixed: Toggle keys stopped working after a loading screen or cut-scene.** A toggle now presses its keys again every 300 ms while it is on, and lets go and presses again once when the game window changes size or position. See [Toggle keep-alive](#toggle-keep-alive).
- **New: custom modes.** Add your own modes with a small `.ini` file in the `modes` folder, without editing the script. See [Custom modes](#custom-modes).
- **New:** Advanced Settings -> **Toggle refresh (ms)**, and tray menu -> More -> **Open modes folder**.

### 9.8

**Fixed: turning the remapper off did not free the keys.** In 9.7 and earlier, switching the remapper off with the panic key only made the keys do nothing: the program still caught every trigger key and then threw the press away, so the game never got it and the keys looked locked.

From 9.8 on, switching the remapper off really lets go of the keys:

- Every trigger key, the scroll-click key, the Y-axis lock key, the page keys, the cheat-sheet key, the keyboard-mouse key and the one-button key are released and work normally.
- The panic key, the status-box key (`F7`) and the window key (`F12`) stay active, so you can always switch back on.
- If the Y-axis lock was on, it is let go.
- Switching profiles, saving or using the **Set** and **Auto** buttons while the remapper is off does not turn the keys back on by accident.
- Switching the remapper on registers all the keys again.

## About

Made by **Dani**.

Dani is handicapped, and makes these tools so that games and programs are easier to play and use, for Dani and for others.

This program was written with the help of AI (Claude, made by Anthropic). Dani came up with the idea and decided how it works and what it should do; the AI wrote the code. This is said openly so that people know how the software was made and where to report a problem if it breaks.

---

# Combo ReMapper 9.10 – Magyar

> ### Elegünk van a várakozásból
>
> - Nagyjából [1,3 milliárd ember, minden hatodik](https://www.who.int/news-room/fact-sheets/detail/disability-and-health), él jelentős egészségi akadállyal. Nem vagyunk réteg.
> - A játékok egyszerre több gombot, hosszú nyomva tartást és őrült püfölést követelnek. Cerebrál paralízisem van. Ezek a követelmények kizárnak.
> - A számítógép már most tud billentyűket átkiosztani, kapcsolni és ismételni. Ezt megtagadni tőlünk döntés.
> - Az akadálymentességi irányelvek évek óta kérik az átállítható irányítást. A „nem tudtuk” nem mentség.
>
> **Azt mondják, nem éri meg. Megérjük, és kérdés nélkül visszavesszük a játékainkat.**

<details>
<summary><strong>Az igazi változat (káromkodással)</strong></summary>

> **A francba a „nem éri meg” dumával! Minden hatodik ember nem kerekítési hiba, és nem könyörgünk tovább.**

</details>

A Combo ReMapper egy billentyűzet-, egér- és kontrollerbemenet-átalakító olyan emberek számára, akik korlátozottan tudják használni a kezüket. Egyetlen billentyűleütés elvégezheti azt, amihez általában több billentyű, egy lenyomva tartott billentyű vagy gyors ismétlések sorozata kell. Minden játék vagy program saját profilt kap, és egy beépített puskalap emlékeztet rá, melyik billentyű mit csinál.

Egyetlen AutoHotkey v2 szkript. Nincs telepítője, és semmilyen további fájlt nem kell beállítani. A program **angolul és magyarul** beszél, és saját nyelvet is hozzáadhatsz.

> ## ⚠️ MESTERSÉGES INTELLIGENCIA FIGYELMEZTETÉS – OLVASD EL ELŐSZÖR
> 
> **Ez a szoftver mesterséges intelligenciával készült.** A kódot egy MI (a Claude, az Anthropic terméke) írta. A szerző, Dani, találta ki az ötletet, eldöntötte, hogyan működjön a program, kipróbálta a saját játékain, és irányította minden változtatást. A kódot az MI írta.
> 
> Ezt nyíltan kimondjuk, mert sokan nem szeretnének MI-vel készült szoftvert használni, és ez tisztességes döntés. Ha inkább nem használnál MI-projektet, ne tedd. Nincs harag.
> 
> **Mit jelent ez neked:**
> 
> - **Nem ellenőrizte és nem auditálta szakember.** Kezeld hobbiprojektként, amely a hozzáférhetőségért készült.
> - **Lehetnek benne hibák**, olyanok is, amelyeket még senki nem talált meg. Néhány funkciót a kiadás előtt nem futtattak le.
> - **Az egészet elolvashatod.** Egyetlen egyszerű szöveges szkript. Olvasd el, vagy kérj meg valakit, akiben megbízol, mielőtt futtatod.
> - **Vizsgáld meg a saját vírusirtóddal**, mint minden letöltést. Az átalakító eszközök téves riasztást válthatnak ki.
> - **Nincs garancia.** Saját felelősségedre használd. Ne használd online vagy versenyjátékokban, mert a fiókodat kitilthatják.
> - **Ha elromlik,** jelezd. Tálcamenü -> Továbbiak -> *Diagnosztika másolása* megadja a részleteket, amelyeket beilleszthetsz egy hibajelentésbe.

> ## ℹ️ CSAK EGY SZÓRAKOZTATÓ PROJEKT
> 
> A Combo ReMapper-ben két rejtett színtéma van, a **Cyber Red** és a **Cyber Yellow**. Ez csak egy szórakoztató projekt. **Semmilyen céggel vagy márkával nem áll kapcsolatban, egyikük sem szponzorálja vagy támogatja.** Lásd: [Rejtett témák](#rejtett-t%C3%A9m%C3%A1k).

**Language / Nyelv:** [English](#combo-remapper-910) | Magyar (ez a rész)

### Nézd meg a bemutatókat

**[Bemutató lejátszási lista a YouTube-on](https://youtube.com/playlist?list=PLdhGZ74KtEfI)**: videók a program használatáról. A legegyszerűbb módja annak, hogy megértsd, mit tud, ha először megnézel egyet.

---

## Tartalom

1. [Bemutató videók](#n%C3%A9zd-meg-a-bemutat%C3%B3kat)
2. [Mit csinál](#mit-csin%C3%A1l)
3. [Kinek készült](#kinek-k%C3%A9sz%C3%BClt)
4. [Mire van szükséged](#mire-van-sz%C3%BCks%C3%A9ged)
5. [Gyors kezdés](#gyors-kezd%C3%A9s)
6. [Hogyan működik](#hogyan-m%C5%B1k%C3%B6dik)
7. [Módok](#m%C3%B3dok)
8. [Kombószavak](#komb%C3%B3szavak)
9. [Kombóreceptek](#komb%C3%B3receptek)
10. [Profilok, lapok és a puskalap](#profilok-lapok-%C3%A9s-a-puskalap)
11. [A beállítási varázsló](#a-be%C3%A1ll%C3%ADt%C3%A1si-var%C3%A1zsl%C3%B3)
12. [Beállítások és testreszabás](#be%C3%A1ll%C3%ADt%C3%A1sok-%C3%A9s-testreszab%C3%A1s)
13. [Automatikus indítás a Windowsszal](#automatikus-ind%C3%ADt%C3%A1s-a-windowsszal)
14. [Nyelvek](#nyelvek)
15. [Quick time eventek](#quick-time-eventek)
16. [Kisegítő eszközök](#kiseg%C3%ADt%C5%91-eszk%C3%B6z%C3%B6k)
17. [Játékkompatibilitás](#j%C3%A1t%C3%A9kkompatibilit%C3%A1s)
18. [Alapértelmezett gyorsbillentyűk](#alap%C3%A9rtelmezett-gyorsbillenty%C5%B1k)
19. [Biztonság](#biztons%C3%A1g)
20. [Hibaelhárítás](#hibaelh%C3%A1r%C3%ADt%C3%A1s)
21. [A program által használt fájlok](#a-program-%C3%A1ltal-haszn%C3%A1lt-f%C3%A1jlok)
22. [Rejtett témák](#rejtett-t%C3%A9m%C3%A1k)
23. [Újdonságok](#%C3%BAjdons%C3%A1gok)
24. [Névjegy](#n%C3%A9vjegy)

---

## Mit csinál

A Combo ReMapper a bemeneted és a játék közé ül. Megnyomsz egy **kiváltót** (billentyűt, egérgombot vagy kontrollergombot), a program pedig elküld helyetted egy **kombót**. Egy kombó lehet egyetlen billentyű, vagy billentyűk, kattintások és egérmozgások hosszú, időzített sorozata.

Mire jó:

- **Billentyűkombinációk helyett egy billentyű.** Shift és Szóköz együtt, Ctrl és C, egy kitérés vagy gurulás: egy leütés.
- **A billentyű nyomva tartása helyett kapcsoló.** Egyszer megnyomod, hogy elinduljon a séta vagy a Shift tartása, még egyszer, hogy leálljon.
- **A gombnyomkodás és a gyors kattintgatás helyett egy leütés.** Egyszer megnyomod, hogy elinduljon a gyors ismétlés, még egyszer, hogy leálljon.
- **Több művelet kevesebb billentyűvel.** Egy billentyű koppintásra egyet, tartásra vagy dupla koppintásra mást csinálhat, a lapokkal pedig egy billentyűkészlet többet is helyettesíthet.
- **Rövid sorozatok futtatása.** Billentyűk, várakozások, kattintások, görgetés és sima egérmozgás egyetlen kombóban.
- **Kontroller használata billentyűzetként és egérként.** A gombok, az irányok és a karok kombókat válthatnak ki, és egy kar mozgathatja az egeret.
- **A billentyűid megjegyzése.** A puskalap felsorolja egy profil minden billentyűjét, a beállítási varázsló pedig elkészíti az első profilodat.

## Kinek készült

A Combo ReMapper azoknak készült, akiknek nehéz a szokásos billentyűzet-, egér- és kontrollerkiosztás, például:

- azoknak, akik **egy kézzel** (balral vagy jobbal) vagy csak néhány elérhető billentyűvel játszanak;
- azoknak, akiknek **korlátozott a kéz- vagy ujjmozgásuk, remegnek, fájdalmuk van vagy fáradékonyak**, és előnyös számukra a kevesebb leütés és a kevesebb tartás;
- azoknak, akiknek **a billentyűkombinációk**, több billentyű együttes nyomva tartása vagy a gyors nyomkodás nehéz vagy fárasztó;
- **gondozóknak, terapeutáknak és hozzáférhetőségi csoportoknak**, akik valaki másnak segítenek beállítani egy játékot;
- mindenkinek, aki **kevesebb egyszerre nyomott billentyűt** és kényelmesebb vezérlést szeretne egy egyjátékos játékban vagy egy mindennapi programban.

A programot egy mozgássérült játékos írta pontosan erre a célra, és minden funkció célja a játék fizikai megterhelésének csökkentése.

**Mire nem való.** Nem online vagy versenyjátékokhoz készült, ahol az automatizálás megszegheti a szabályokat, és a fiókokat kitilthatják. Lásd: [Játékkompatibilitás](#j%C3%A1t%C3%A9kkompatibilit%C3%A1s).

---

## Mire van szükséged

- Windows 10 vagy 11.
- [AutoHotkey v2](https://www.autohotkey.com/) (csak v2, a v1 nem jó).
- A `Combo_ReMapper_9_10.ahk` szkript, **vagy** a lefordított `Combo_ReMapper_9_10.exe`, amelyhez nem kell telepített AutoHotkey.

### Az .exe

Kattints duplán a `Combo_ReMapper_9_10.exe` fájlra. Ugyanazt a szkriptet tartalmazza, mint az `.ahk` fájl. Tartsd saját mappában, a `profiles` mappa mellett.

A vírusirtók gyakran megjelölik a lefordított AutoHotkey fájlokat, és ez nincs digitálisan aláírva, ezért a Windows figyelmeztetést mutathat. Ha nem vagy biztos benne, használd az `.ahk` fájlt, amelyet el is olvashatsz.

Ha magad szeretnéd lefordítani, nyisd meg az **Ahk2Exe** programot (az AutoHotkey-jel együtt települ), forrásnak válaszd a `Combo_ReMapper_9_10.ahk` fájlt, válassz 64 bites v2 alapfájlt, és nyomd meg a **Convert** gombot.

Futtasd rendszergazdaként (ez az alapértelmezés), ha a játék rendszergazdaként fut.

## Gyors kezdés

1. Telepítsd az AutoHotkey v2-t (az `.exe` használatakor ez kihagyható).
2. Tedd a `Combo_ReMapper_9_10.exe` vagy a `Combo_ReMapper_9_10.ahk` fájlt egy saját mappába, és kattints rá duplán. Megjelenik egy tálcaikon.
3. Az első indításkor előbb kiválasztod a **nyelvet** (angol, magyar, vagy a `lang` mappa bármelyik nyelvfájlja). Utána egy üdvözlőablak felajánlja a **beállítási varázslót**. Nyomd meg a *Varázsló megnyitása* gombot.
4. Válaszolj a kérdésekre: melyik kezedet használod, mi legyen a profil neve, melyik program a játék, mely billentyűket használja már a játék, és mit szeretnél, hogy egy billentyű csináljon.
5. Nyomd meg a **Profil létrehozása** gombot, olvasd el az összefoglalót, és erősítsd meg.
6. Indítsd el a játékot, nyomd meg az **F1** billentyűt a billentyűid megtekintéséhez, és játssz. Az **F2** (bal kéz) vagy az **F8** (jobb kéz) mindent ki- és bekapcsol.

Kész profil használatához másold az `.ini` fájlját a szkript melletti `profiles` mappába, majd válaszd ki a főablakban vagy a **tálcaikon -> Profilváltás** menüben.

A program magyar nyelvű használatához lásd: [Nyelvek](#nyelvek).

## Hogyan működik

A főablak minden sora:

> **Kiváltó** → **Kombó**, egy **Móddal**

Amikor megnyomod a kiváltót, a program elküldi a kombót a játéknak. A sorok csak akkor reagálnak, amikor a **Célprogram** van előtérben. Hagyd üresen a célprogramot (vagy írd be: `(any)`), hogy minden ablakban reagáljanak.

| Rész | Mi ez |
| --- | --- |
| **Kiváltó** | A billentyű vagy egérgomb, amelyet megnyomsz. A mellette lévő **Vál.** gomb figyeli a következő leütésedet, és beírja. |
| **Kombó** | Amit a program elküld, vesszővel elválasztott szavakként (lásd: [Kombószavak](#komb%C3%B3szavak)). Az **Auto** gomb a lenyomott billentyűidet rögzíti a kombóba. |
| **Mód** | Hogyan viselkedik a kiváltó (lásd: [Módok](#m%C3%B3dok)). |
| **Be** | A jelölőnégyzet, amely egyetlen sort kapcsol be vagy ki. |

Kattints jobb gombbal egy sorra további eszközökért: próbaindítás, az ismétlési időköz beállítása, egérműveletek beszúrása, sor megkettőzése vagy törlése.

Amíg az átalakító **ki van kapcsolva** (vészleállító billentyű), a program egyetlen billentyűdet sem fogja el: minden billentyű egyenesen a játékhoz vagy a programhoz megy, és pontosan úgy működik, mint máskor. Lásd: [Biztonság](#biztons%C3%A1g).

## Módok

A programban a módok nevei magyarul jelennek meg (Tartás, Kapcsoló, Lenyomás, Turbó, Kopp/Tart, Dupla, Auto-turbó). Itt az angol nevek szerepelnek, hogy könnyű legyen összevetni a leírásokkal.

| Mód | Mit csinál |
| --- | --- |
| **Hold** (Tartás) | Elküldi a kombót, amíg nyomva tartod a kiváltót, és elengedi, amikor felengeded. |
| **Toggle** (Kapcsoló) | Egyszer megnyomod, hogy lenyomva tartsa a billentyűket, még egyszer, hogy elengedje. Amíg be van kapcsolva, 0,3 másodpercenként újra megnyomja a billentyűket, így töltőképernyőkön át is nyomva maradnak (lásd: [Kapcsoló frissítése](#kapcsol%C3%B3-friss%C3%ADt%C3%A9se)). |
| **Press** (Lenyomás) | A kombó egy gyors leütése minden alkalommal. |
| **Turbo** (Turbó) | Gyorsan ismétli a kombót, amíg nyomva tartod a kiváltót. |
| **TapHold** (Kopp/Tart) | Egy gyors koppintás az első billentyűt küldi, a tartás a másodikat. |
| **DblTap** (Dupla) | Két gyors leütés (0,35 másodpercen belül) elküldi a kombót. |
| **TglTurbo** (Auto-turbó) | Egyszer megnyomod, és a kombó magától ismétlődik, még egyszer megnyomod, és leáll. Jó automatikus kattintáshoz és automatikus nyomkodáshoz. |

### Kapcsoló frissítése

Egy Toggle sor egyszer nyomja le a billentyűit. Egyes játékok törlik a bemenetüket, amikor betöltenek egy pályát vagy lejátszanak egy átvezető jelenetet, és utána akkor is figyelmen kívül hagyják a billentyűt, ha a Windows szerint még le van nyomva. A 9.9-től, amíg egy Toggle be van kapcsolva, a program 300 ezredmásodpercenként újra megnyomja a billentyűket. Egy valódi billentyűzet is ezt teszi, ha nyomva tartasz egy billentyűt. Ha a játék ablakának mérete vagy helye megváltozik, egyszer el is engedi, majd újra megnyomja őket. Az egérgombokat csak ilyenkor nyomja meg újra, így nem kerül elküldésre felesleges kattintás.

- Az időt a **Speciális beállítások -> Kapcs. frissítés (ms)** mezőben változtathatod. A 0 kikapcsolja. Profilonként mentődik.
- Egy egyéni mód saját időt és stílust is megadhat (lásd lent).

### Egyéni módok

A szkript melletti `modes` mappa minden `.ini` fájlja egy módot ad a Mód legördülő listához. Az egyéni mód a beépített motorok egyikén fut, és annak beállításait változtatja meg, így soha nem kell a szkriptet szerkesztened. A mappát a **tálcaikon -> Továbbiak -> Módok mappájának megnyitása** menüpontból nyithatod meg, és egy fájl hozzáadása vagy módosítása után újra kell indítanod a programot. Az első indításkor a program létrehozza a mappát három példával és egy `_README.txt` fájllal.

```ini
Name=Slow double-tap
Name_hu=Lassú dupla koppintás
Engine=doubletap
DoubleMs=700
```

| Kulcs | Jelentés |
| --- | --- |
| `Name` | A név a legördülő listában (kötelező). A `Name_hu` a magyar név. |
| `Engine` | `hold`, `toggle`, `press`, `turbo`, `taphold`, `doubletap` vagy `autoturbo` (kötelező). |
| `TapMs` | TapHold: az ennyi ezredmásodpercen belül felengedett leütés koppintás (alapból 250). |
| `DoubleMs` | DblTap: a két leütés között megengedett idő (alapból 350). |
| `TurboMs` | Turbo és TglTurbo: az alapértelmezett ismétlési időköz (alapból 60). |
| `KeepMs` | Toggle: milyen gyakran küldi újra a tartott billentyűket, ezredmásodpercben. 0 = soha. Ha kimarad, a profil beállítását használja. |
| `KeepStyle` | Toggle: `repeat` (újra elküldi a lenyomást, ez az alapértelmezés) vagy `repress` (elengedi, majd újra megnyomja). |
| `Id` | Rövid azonosító betűkből, számjegyekből, `-` és `_` jelekből. Ha kimarad, a fájl nevét használja. |
| `Info` | Megjegyzés magadnak. |
| `Enabled=0` | Törlés nélkül kikapcsolja a fájlt. |

Mentsd a fájlt UTF-8 kódolással. A `;` jellel kezdődő sorok megjegyzések. A profil az egyéni módot az azonosítójával jegyzi meg, tartaléknak pedig megtartja a beépített motort, így egy olyannak megosztott profil is működik, akinek nincs meg a fájlod, a szokásos időzítéssel. Egy módot úgy oszthatsz meg, hogy elküldöd az `.ini` fájlját.

## Kombószavak

A szavakat vesszővel válaszd el.

| Szó | Jelentés |
| --- | --- |
| `w`, `shift`, `space`, `f5` | Billentyűk név szerint |
| `d150` vagy `150` | Várj 150 ezredmásodpercet (egyetlen számjegy valódi billentyű) |
| `mlc` `mrc` `mmc` | Bal, jobb és középső kattintás |
| `mdc` | Dupla kattintás |
| `mdown` `mup` | A bal gomb lenyomva tartása és felengedése |
| `mwd5` `mwu5` | Görgetés le vagy fel 5 fokot |
| `m10,-5` | Az egér mozgatása 10-zel jobbra és 5-tel felfelé (relatív) |
| `mx400,300` | Az egér mozgatása a 400,300 képernyőpozícióra |
| `mm200,0,500` | Sima mozgás: 200 képpont jobbra 500 ezredmásodperc alatt |
| `mshake12,600` | Kamerarázkódás legfeljebb 12 képponttal 600 ezredmásodpercig |
| `mwave0,30,600,15` | Fel-le hullámzás 30 képponttal 15 ezredmásodpercenként 600 ezredmásodpercig |
| `mh300,0` | Egyenletes mozgás másodpercenként 300 képponttal, amíg egy Hold sor nyomva van vagy egy Toggle sor be van kapcsolva |
| `down:q` `up:q` | Egy billentyű (vagy egérgomb, például `lbutton`) lenyomva tartása több lépésen át, majd elengedése |
| `burst:x,30,40` | Az `x` megnyomása 30-szor, 40 ezredmásodperces időközzel (egybillentyűs gombnyomkodás) |
| `alt:x/c,30,40` | Az `x` és a `c` váltogatása 30-szor (bal/jobb nyomkodás) |
| `hold:x,800` | Az `x` tartása 800 ezredmásodpercig, majd elengedése |

A `burst`, az `alt` és a `hold` a Press, Turbo, TglTurbo és DblTap módban működik.

## Kombóreceptek

Másold ezeket a kombómezőbe.

| Amit szeretnék | Kombó |
| --- | --- |
| Shift és Szóköz együtt | `down:lshift,d30,space,d40,up:lshift` |
| Egy billentyű tartása fél másodpercig | `down:e,d500,up:e` |
| Egy billentyű háromszori koppintása | `e,d60,e,d60,e` |
| Dupla kattintás | `mdc` |
| Jobb gomb tartása 1 másodpercig | `down:rbutton,d1000,up:rbutton` |
| Ctrl és görgetés (nagyítás) | `down:lctrl,mwd1,up:lctrl` |
| Másolás / beillesztés | `down:lctrl,c,up:lctrl` / `down:lctrl,v,up:lctrl` |
| Alt és Tab | `down:lalt,tab,d100,up:lalt` |
| Görgetés, majd kattintás | `mwd3,d50,mlc` |
| Előre séta, majd fordulás | `down:w,d1000,down:a,d200,up:a,up:w` |
| Húzás az egérrel | `mx400,300,mdown,d50,mm200,0,500,mup` |
| Billentyű tartása és az egér rázása | `down:lctrl,mwave0,30,600,15` |
| Billentyű tartása és a görgő használata | `down:q,mwd2,d40,mwu2,d40` |
| Automatikus kattintás | sormód **TglTurbo**, kombó `mlc`, időköz 20 |
| Egy billentyű automatikus nyomkodása | sormód **TglTurbo**, kombó `e`, időköz 20 |
| Végtelen séta | sormód **Toggle**, kombó `w` |

## Profilok, lapok és a puskalap

**Profilok.** Egy profil egy sorkészlet a beállításaival, `.ini` fájlként mentve a `profiles` mappában. Válts a főablakból vagy a tálcamenüből. Az **Automatikus profilváltás játék szerint** magától profilt vált, amikor olyan játékra váltasz, amelynek a profiljában az a célprogram szerepel. A **Profil exportálása** a vágólapra másolja a profilt, az **Importálás** pedig visszahozza.

**Lapok.** Minden lap egy profil. A **Beállítások -> Lapok...** ablakban add hozzá a profilokat a kívánt sorrendben, majd válassz egy **Következő lap billentyűt** és egy tetszőleges **Előző lap billentyűt**. Az utolsó lap után a Következő visszamegy az elsőre. A lenyomva tartott billentyűket minden váltásnál elengedi. Az állapotdoboz és a puskalap mutatja, melyik lapon vagy, például „2. lap a 4-ből".

**Puskalap.** Állíts be egy puskalap-billentyűt ugyanabban az ablakban (a kész profilokban az F1).

- Első leütés: a profil és az összes lapja minden billentyűje, mindegyikhez közérthető megjegyzéssel.
- Második leütés: ugyanez a lista, mindegyik billentyű pontos kombójával.
- Harmadik leütés: bezárja.

A hosszú listákat oszlopokra osztja, hogy minden elférjen. A sorok megjegyzései a profilfájl `Note=` soraiból származnak.

### Biztonsági mentések, profiltár és frissítések

Mindez egy helyen is elérhető: **Beállítások -> Frissítések, profiltár és mentések...**

- **Biztonsági mentések.** Mielőtt egy profilfájlt felülír, a program a régi változatot a `profiles\_backups` mappába másolja. Profilonként a legújabb 15 marad meg. A tálcaikon -> Továbbiak -> **Profil korábbi verziójának visszaállítása...** dátummal, idővel és sorszámmal listázza őket. A jelenlegi változatot előbb elmenti, így a visszaállítás visszavonható.
- **Kombó rögzítése időzítéssel.** Pipáld be az **Az Auto az időzítést is rögzíti** négyzetet (a **+ Kombó hozzáadása** mellett), nyomd meg egy sor **Auto** gombját, végezd el a műveletet, és nyomd meg az Esc billentyűt. Felvétel közben a billentyűid és kattintásaid nem kerülnek elküldésre a játéknak vagy a programnak, és a sorok billentyűi ki vannak kapcsolva. A billentyűket és a bal, jobb és középső egérgombot a közöttük lévő várakozásokkal együtt rögzíti. Egy gyors leütés egy szó lesz (`e`, `mlc`). Egy hosszabb nyomás `down:` és `up:` lesz várakozással, például `down:e,d500,up:e`. Legfeljebb 300 eseményt vagy 30 másodpercet rögzít, az egérmozgást nem (arra használd a Beszúrás egérmozgás menüpontokat). Ellenőrizd az eredményt, és nyomd meg az **Alkalmaz** gombot.
- **Profiltár.** A tálcaikon -> Továbbiak -> **Profiltár...** a projekt GitHubon lévő `profiles` mappájának profiljait listázza. Válassz egyet, és nyomd meg az **Importálás** gombot. Új profilként menti (meglévő profilt soha nem ír felül), és megnyitja. A profilok egyszerű szöveges fájlok, ezért használat előtt olvasd el őket.
- **Frissítések keresése.** Indítás után kb. 15 másodperccel, naponta legfeljebb egyszer a program megkérdezi a GitHubot a legújabb kiadásról. Ha van újabb verzió, Windows-értesítést és egy sort kapsz az állapotdobozban, soha nem egy felugró ablakot egy játék közepén. Rólad és a profiljaidról semmi nem kerül elküldésre. Kikapcsolható a tálcaikon -> Továbbiak -> **Frissítések keresése indításkor** menüponttal, vagy kézzel is kereshetsz a **Frissítések keresése most** paranccsal.
- **Hálózat ki/be.** **Beállítások -> Frissítések, profiltár és mentések... -> Hálózati funkciók engedélyezése** (a tálcamenüben is, a Továbbiak alatt). Ha kikapcsolod, a program soha nem nyit hálózati kapcsolatot: nincs frissítéskeresés és profiltár. Ez a két hálózati funkciója van a programnak.
- **Saját forrás.** A tálcaikon -> Továbbiak -> **Frissítési és profiltár-forrás...** egy másik GitHub-projektre (egy forkra vagy a saját tárodra) állítja át a frissítéskeresést és a profiltárat. Add meg `tulajdonos/név` alakban, majd a tár mappáját a projekten belül. Hagyd üresen a mezőt az alapértelmezéshez való visszatéréshez (`onehandmade/combo_remapper` és `profiles`). Szándékosan csak GitHub-projektet fogad el. A választás a `remapper_global.ini` fájlba mentődik.

## A beállítási varázsló

Nyisd meg a **tálcaikon -> Beállítási varázsló...** menüből. Kész profilt készít:

1. Válaszd ki a kezedet. Ezután olyan billentyűket választ, amelyeket az a kéz könnyen elér: bal kéz esetén F, G, X, T, B és a számbillentyűk; jobb kéz esetén J, K, L, U, I, O, H, N, M és a numerikus billentyűzet.
2. Nevezd el a profilt, és válaszd ki a játék programját a megnyitott programok listájából.
3. Sorold fel a billentyűket, amelyeket a játék már használ. A varázsló ezeket soha nem veszi el.
4. Jelöld be, mit szeretnél, hogy egy billentyű csináljon: előre séta, automatikus kattintás, egy billentyű automatikus nyomkodása, Shift tartása, Ctrl tartása vagy Shift + Szóköz együtt.

A **Mit csinál mindez?** gomb elmagyaráz minden kérdést és gombot, és minden mezőhöz tartozik egy súgóbuborék. Mentés előtt pontosan megmutatja, mit fog létrehozni, és megerősítést kér.

## Beállítások és testreszabás

Nyisd meg a **Beállításokat** a tálcaikonról.

| Hol | Mit változtathatsz |
| --- | --- |
| **Beállítások** | Bemeneti mód, nyelv, indítás (az **Automatikus indítás a Windows indulásakor** azonnal érvényesül, és ha lehet, rendszergazdai joggal, UAC-kérdés nélkül indítja a programot bejelentkezéskor) és megjelenítési beállítások, a görgetéskattintás-billentyű és az Y-tengely zárolás billentyűje. (A vészleállító billentyű a főablakban van.) |
| **Beállítások -> Lapok...** | Következő lap billentyű, előző lap billentyű, a lapok listája és a puskalap-billentyű. |
| **Beállítások -> Kontroller...** | Kontrollertípus és karbeállítások. A kontroller alapból ki van kapcsolva. |
| **Beállítások -> Kisegítő eszközök...** | Ablakbillentyű, remegésszűrő, billentyűzetes egér és egygombos vezérlés (lásd: [Kisegítő eszközök](#kiseg%C3%ADt%C5%91-eszk%C3%B6z%C3%B6k)). |
| **Beállítások -> Keret nélküli ablak...** | A játék ablakának keret nélkülivé tétele (lásd: [Keret nélküli ablak](#keret-n%C3%A9lk%C3%BCli-ablak)). |
| **Beállítások -> Testreszabás...** | Állapotdoboz: szövegméret, átlátszóság, háttérszín, és hogy megmutassa-e a sor nevét, amikor egy sor lefut (és meddig). Puskalap: szövegméret, meddig marad fent, színek, pozíció. |
| **Speciális beállítások** | Billentyű- és egéridőzítés, **Kapcs. frissítés (ms)** (lásd: [Kapcsoló frissítése](#kapcsol%C3%B3-friss%C3%ADt%C3%A9se)), **Automatikus érzékelés (mp)** (meddig figyel az Auto, a Vál. és az Auto gomb (automata gomb választás), 3-tól 120-ig), „engedj el mindent, ha a játék elveszti a fókuszt", Futtatás rendszergazdaként, a naplófájl írása, valamint színek és téma. |

A bemeneti módok (**Játék**, **Klasszikus**, **Hibrid**) a billentyűk küldésének módját változtatják. Ha egy játék nem veszi figyelembe a billentyűket, próbálj ki másik módot (a tálcamenüben is megtalálod).

Vidd az egeret egy beállítás fölé a Beállítások ablakban egy rövid magyarázatért. A tálcamenü **Súgó...** pontja a program belsejében a teljes leírást tartalmazza.

## Keret nélküli ablak

Eltávolítja a játék ablakának címsorát és keretét, és a képernyőre nyújtja.

1. Indítsd el a játékot. Ha kizárólagos teljes képernyőn fut, állítsd **ablakos** módra a játék videóbeállításaiban.
2. Nyisd meg a **Beállítások -> Keret nélküli ablak...** ablakot, és válaszd ki a játékot a futó programok listájából.
3. Pipáld be a **Keret nélküli játékablak** négyzetet, válaszd ki a méretet (teljes képernyő, látható tálca, vagy a játék saját mérete középen) és a monitort, majd nyomd meg az **Alkalmaz** gombot.
4. Térj vissza a játékhoz. A változás kb. egy másodperccel azután történik meg, hogy nincs Combo ReMapper ablak előtérben.

A tálcamenü **Keret nélküli játékablak** pontja ki- és bekapcsolja. A választás profilonként mentődik. Az itt kiválasztott játék **nem** korlátozza, hol működnek a kombóid (az a **Célprogram**).

A már keret nélküli ablakhoz nem nyúl, és egyes játékok rossz méretben rajzolják újra magukat. A normál ablak visszakapásához vedd ki a pipát, vagy lépj ki a programból.

## Automatikus indítás a Windowsszal

Ez a rész részletesen leírja, mit csinál az **Automatikus indítás a Windows indulásakor** jelölőnégyzet, hogyan ellenőrizheted, és mit tegyél, ha nem működik.

### Bekapcsolás és kikapcsolás

Nyisd meg a **Beállításokat** (tálcaikon -> Beállítások), és pipáld be az **Automatikus indítás a Windows indulásakor** jelölőnégyzetet az *Indítás, megjelenítés és bevitel* csoportban. Azonnal érvényesül, nem kell megnyomnod a *Beállítások mentése* gombot. Egy rövid üzenet megmondja, hogyan állította be (lásd lent). A jelölőnégyzet kikapcsolása mindent töröl, amit létrehozott.

### A két indítási mód

A program először a jobbik módot próbálja, és ha nem sikerül, a másodikra vált. Egyszerre csak az egyik aktív.

|  | **1. Ütemezett feladat** (előnyben) | **2. Indítási bejegyzés** (tartalék) |
| --- | --- | --- |
| **Mikor használja** | Ha a program rendszergazdaként fut (ez az alapértelmezés), és a Windows engedi a feladat létrehozását. | Ha a feladat nem hozható létre, például mert a program nem rendszergazdaként fut. |
| **Mit hoz létre** | Egy `ComboReMapper_AutoStart` nevű feladatot a Windows Feladatütemezőjében. | Egy `AHK_ComboRemapper` nevű értéket itt: `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`. |
| **Mikor indul** | Kb. 5 másodperccel azután, hogy **te** bejelentkeztél. | Bejelentkezéskor. |
| **Jogok** | A legmagasabb jogok, ezért **nincs UAC-kérdés** indításkor. | Először normál jogok. A program utána maga kér rendszergazdai jogot, így a Windows minden indításkor UAC-kérdést mutathat. Ha nem látod vagy nem fogadod el, a program nem indul el. |
| **Az üzenet, amit látsz** | *Az automatikus indítás be van kapcsolva (bejelentkezéskor, rendszergazdai joggal indul).* | *Az automatikus indítás be van kapcsolva (a Windows minden indításkor rendszergazdai jogot kérhet).* |

Ha egyik sem hozható létre, az *Az automatikus indítást nem sikerült beállítani* üzenetet látod, és a jelölőnégyzet magától kikapcsol.

### Mit tartalmaz az ütemezett feladat

A feladat egy XML-fájlból készül, így elkerüli az egyszerű feladatok korlátait:

- Csak az aktuális felhasználó bejelentkezésekor indul, a legmagasabb elérhető jogokkal.
- Az `AutoHotkey`-t a szkript teljes elérési útjával és az `/autostart` szóval futtatja, munkamappának a szkript mappáját használja. (A lefordított változatot közvetlenül indítja.)
- **Akkumulátoron is elindul**, és nem áll le, ha a laptop akkumulátorra vált.
- **Nincs időkorlátja** (egy egyszerű feladatot 3 nap után leállít a Windows).
- Ha már fut egy példány, nem indít másodikat.
- Ha az indítás kimaradt, amint lehet, elindul.

### Mi történik bejelentkezéskor

1. A Windows elindítja a programot az `/autostart` kapcsolóval.
2. A program megnyitja a legutóbb használt profilt. Ha az már nem létezik, az első megtalált profilt nyitja meg. Az **Automatikus profilváltás játék szerint** bekapcsolva profilt vált, amikor elindítasz egy játékot.
3. A napló (`combo_remapper.log`) egy *Started* sort kap, amely így végződik: *started by Windows auto-start*. Ebből látod, hogy tényleg a Windows indította el.

### Amit érdemes tudni

- **Az elérési utat eltárolja.** A feladat és a bejegyzés megjegyzi, hol volt a szkript és az AutoHotkey, amikor bepipáltad a négyzetet. Ha átmozgatod vagy átnevezed a szkriptet, másik meghajtóra teszed, vagy az AutoHotkey-t másik helyre telepíted újra, kapcsold ki, majd be a jelölőnégyzetet.
- **A szkript olyan meghajtón legyen, amely bejelentkezéskor már elérhető.** Egy pendrive vagy hálózati meghajtó még nem biztos, hogy kész.
- **Windows-felhasználónként érvényes.** A gép többi felhasználóját nem érinti.
- **Zárolt gépek.** Egy munkahelyi vagy iskolai gép nem biztos, hogy engedi a feladatokat vagy az indítási bejegyzéseket, és egyes vírusirtók blokkolják a `schtasks.exe`-t. Ilyenkor azt az üzenetet kapod, hogy nem sikerült beállítani.
- **A játékaidat nem módosítja.** A program elindul és vár. A sorok csak akkor reagálnak, amikor a **Célprogram** van előtérben.

### Hogyan ellenőrizheted magad

| Hol | Mit keress |
| --- | --- |
| **Az üzenet** | A három üzenet közül melyik jelent meg, amikor bepipáltad a négyzetet. |
| **A napló** (tálcamenü -> Továbbiak -> **Naplófájl megnyitása**) | Az *Auto-start:* kezdetű sorok. Ezek ezt mondják: *scheduled task created for ...*, vagy *the scheduled task could not be created (code ...)* a Windows saját hibaszövegével, vagy *start-up entry written*, vagy *nothing could be written*. Újraindítás után keresd: *started by Windows auto-start*. |
| **Feladatütemező** (nyomd meg a Windows gombot, és írd be: `Feladatütemező`) | Nyisd meg a *Feladatütemező-tár* részt, és keresd a `ComboReMapper_AutoStart` feladatot. Jobb gombbal a *Futtatás* paranccsal újraindítás nélkül kipróbálhatod. |
| **Feladatkezelő -> Indítás** | Csak a tartalék módnál: az AutoHotkey bejegyzésének szerepelnie kell a listán, *Engedélyezve* állapotban. |

### Ha nem indul el

1. Pipáld be újra a négyzetet, és olvasd el az üzenetet.
2. Nyisd meg a naplót, és olvasd el az *Auto-start:* sorokat. Ha azt írja, hogy a feladat nem hozható létre, másold ki ezeket a sorokat.
3. Győződj meg róla, hogy a program **rendszergazdaként** futott, amikor bepipáltad (alapból ezt kéri). Enélkül csak a tartalék módot tudja használni.
4. Nézd meg, hogy a szkript még ugyanazon az elérési úton van-e, és hogy az AutoHotkey v2 telepítve van-e.
5. Indítsd újra a Windowst, és nézd meg a naplóban a *started by Windows auto-start* szöveget.
6. Ha még mindig nem működik, küldd el egy hibajelentésben az *Auto-start:* sorokat és a látott üzenetet.

## Nyelvek

A program **angolul** és **magyarul** érhető el. Ez magában foglalja a menüket, ablakokat, súgóbuborékokat, a Súgó ablakot, a varázslót, a módok neveit és a Névjegy ablakot. Tetszőleges számú további nyelvet hozzáadhatsz.

- Válaszd ki a nyelvet a **Beállításokban** (a Nyelv legördülő listában) vagy a **tálcamenüben** (Továbbiak -> Nyelv). A program felajánlja az újraindítást, hogy az új nyelv mindenhol érvényesüljön.
- **Készíts saját nyelvet.** A Beállításokban nyomd meg a **Sablon exportálása** gombot. Ez létrehozza a `lang\template.po` fájlt a program minden angol szövegével. Fordítsd le (minden `msgid` az angol szöveg, minden `msgstr` a te fordításod), és írd a fájl elejére egy megjegyzéssorba, hogy `# Language: A nyelv neve`. Az üresen hagyott `msgstr` az angol szöveget tartja meg.
- **Nyelvfájlok hozzáadása.** A Beállításokban nyomd meg a **Nyelvfájl hozzáadása...** gombot (a tálcamenüben is megtalálod a Nyelv alatt), és válassz ki egy vagy **több** `.po` fájlt egyszerre. A program átmásolja őket a `lang` mappába, és a nyelvlistában azonnal megjelennek. Ezután felajánlja, hogy átvált az új nyelvre, és újraindul. A `.po` fájlokat magad is bemásolhatod a `lang` mappába (a **Mappa megnyitása** gombbal megtalálod), például `lang\de.po`.
- A `lang` mappa minden `.po` fájlja külön nyelv, így a fájlokat meg lehet osztani, és annyit tarthatsz meg, amennyit csak szeretnél. Ha egy fájl neve megegyezik egy beépített nyelvével, felülírja annak szövegeit.
- Oszd meg a fordításodat egy hibajelentés (issue) vagy egy pull request megnyitásával, és be lehet építeni a programba.

## Quick time eventek

A quick time eventek (időzített gombkérések) nehezek, ha gyors és pontos leütések kellenek. Ezek a segítők képernyőolvasás nélkül könnyítik meg őket. Használj egy billentyűt gombonként, és csak annak a gombnak a billentyűjét nyomd meg, amelyet a kérés mutat, mert egy rossz gomb egyes minijátékokat véget vethet.

| Kérés | Sormód | Kombó | Mi történik |
| --- | --- | --- | --- |
| Gombnyomkodás | **Press** | `burst:x,30,40` | Egy leütés 30-szor megnyomja az `x`-et, 40 ezredmásodperces időközzel (kb. 1,2 másodperc), aztán leáll |
| Bal-jobb nyomkodás | **Press** | `alt:x/c,30,40` | Egy leütés 30-szor váltogatja az `x`-et és a `c`-t |
| Gomb tartása | **Press** | `hold:x,1000` | Egy leütés 1 másodpercig tartja az `x`-et, aztán elengedi |
| Nyomkodás, ameddig kell | **TglTurbo** | `x` | Egyszer megnyomod az indításhoz, még egyszer a leállításhoz |
| Nyomkodás, amíg nyomva tartod a billentyűt | **Turbo** | `x` | Csak addig ismétel, amíg nyomva tartod a kiváltót |

- A **vészleállító billentyű** azonnal leállítja a sorozatot.
- A beállítási varázsló létre tudja hozni ezeket a sorokat (jelöld be a nyomkodás, váltogatás és tartás lehetőségeket).
- A programhoz tartozik egy kész profil, a `QTE helper (RPCS3 face buttons)`: a négy gomb az 1-től 4-ig terjedő billentyűkön, plusz egy váltogatós nyomkodás, egy tartás és két „nyomkodd tovább" billentyű. Másold az `.ini` fájlját a `profiles` mappába. Az RPCS3 emulátor PlayStation-stílusú V, X, B és C kiosztását használja; cseréld a betűket a saját játékodhoz.
- A sorozat hossza és sebessége a kombóban van: változtasd a `30`-at (hányszor) és a `40`-et (hány ezredmásodperces időközzel).

## Kisegítő eszközök

Nyisd meg a **Beállítások -> Kisegítő eszközök...** ablakot (vagy a tálcamenüt). A beállítások az egész programra érvényesek, nem profilonként.

### Szerkesztés játék közben

Nyomd meg az **ablakbillentyűt** (alapból `F12`), hogy a Combo ReMapper ablaka a játék elé kerüljön, és nyomd meg újra, hogy elrejtse és visszatérj a játékhoz. A tálcaikonra duplán kattintva ugyanez történik.

- Amíg az ablak elöl van, a sorbillentyűk ki vannak kapcsolva, így nyugodtan gépelhetsz a mezőkbe anélkül, hogy bármi elsülne. Amikor visszatérsz a játékhoz, újra bekapcsolnak.
- A játéknak ablakos vagy szegély nélküli módban kell futnia. Egy kizárólagos teljes képernyős játék bármelyik ablakot elrejtheti.
- A játékról való elváltás a lenyomva tartott billentyűket és kapcsolókat is elengedi, így szerkesztés közben semmi nem ragad be (ez a fókuszvesztés-biztonsági beállítás, és Célprogramot igényel).
- Az ablak bezárása az X-szel továbbra is kilép a programból. Az elrejtéshez használd az ablakbillentyűt.

### Remegésszűrő

Segít, ha remeg a kezed, vagy véletlenül nyomsz meg billentyűket.

- **Az ismételt leütés figyelmen kívül hagyása ennyi időn belül (ms).** Miután egy leütést elfogadott, ugyanannak a kiváltónak egy újabb leütését ezen az időn belül figyelmen kívül hagyja. Próbálj 150-től 400-ig. A 0 kikapcsolja.
- **A billentyűt ennyi ideig kell nyomva tartani (ms).** Egy leütés csak akkor számít, ha ennyi ideig lenyomva tartod. A 0 kikapcsolja.

A **DblTap** sorokra nem vonatkozik, mert ezekhez két gyors leütés kell.

### Billentyűzetes egér

A billentyűzettel mozgatja a kurzort és kattint, arra az esetre, ha az egér használata nehéz. Kapcsold be és ki a saját billentyűjével (alapból `F11`) vagy a tálcamenü **Továbbiak -> Billentyűzetes egér be / ki** pontjával.

| Művelet | Alapértelmezett billentyű |
| --- | --- |
| Mozgás fel / balra / le / jobbra | `E` / `S` / `D` / `F` |
| Bal / jobb / középső kattintás | `Q` / `W` / `R` |
| Görgetés fel / le | `T` / `G` |

- Egy kattintásbillentyű nyomva tartásával húzhatsz.
- A kurzor gyorsul, minél tovább tartasz nyomva egy mozgásbillentyűt (az ablakban kikapcsolható). A **Sebesség** képpont/másodpercben értendő.
- A billentyűk csak akkor működnek, amikor a billentyűzetes egér BE van kapcsolva. A **vészleállító billentyű** azonnal kikapcsolja.
- Bármelyik billentyűt megváltoztathatod az **Auto gomb** (automata gomb választás) gombbal. Az üresen hagyott billentyűt nem használja.

### Egygombos vezérlés

Egy billentyű végigléptet a műveleteiden, így egyetlen kapcsoló vagy gomb is elég.

1. Nyomd meg a kapcsolóbillentyűt. Megjelenik a képernyőn a profil műveleteinek listája.
2. **Automatikus mód:** a kiemelés magától halad lefelé a listán. Nyomd meg a billentyűt, amikor a kívánt művelet ki van emelve. **Léptető mód:** koppints a billentyűre a következő műveletre lépéshez, tartsd nyomva kb. 0,7 másodpercig a kiválasztáshoz.
3. A kiválasztott művelet úgy fut le, mintha a saját billentyűjét nyomtad volna meg.

A **Press**, **Toggle** és **TglTurbo** sorokkal működik a legjobban. A lista minden sor megjegyzését mutatja, utána a módját. Magától bezárul, ha semmit nem választasz. A sebességet lépésenkénti ezredmásodpercben állíthatod. Tálcamenü pont: **Egygombos vezérlés menü**.

### Sormegjegyzések

Kattints jobb gombbal egy sorra, és válaszd a **Sormegjegyzés szerkesztése...** pontot, hogy közérthető nevet adj neki, például „Előre séta". A megjegyzések megjelennek a puskalapon, az egygombos vezérlésben és az állapotdobozban: amikor egy sor lefut, az állapotdoboz felvillantja a megjegyzését (BE vagy KI felirattal a kapcsolóknál és az automatikus ismétléseknél). A megjegyzés nélküli sor a szokásos üzenetet mutatja, például a billentyűt és hogy mit küld. Ezt kikapcsolhatod, vagy megváltoztathatod, meddig látszik, a **Beállítások -> Testreszabás...** ablakban. A profil mentéséhez nyomd meg az **Alkalmaz** gombot.

## Játékkompatibilitás

A Combo ReMapper úgy működik, hogy bemenetet küld a játéknak, ugyanúgy, mint egy billentyűzet vagy egér. Hogy egy játék elfogadja-e, az a játéktól függ, online játékoknál pedig a csaló elleni védelmétől.

### Kompatibilitási lista

Játékok és programok, amelyekkel a szerző használta:

| Játék / platform | Állapot | Megjegyzés |
| --- | --- | --- |
| PCSX2 emulátor | ✅ Működik | Teljesen kompatibilis |
| GTA San Andreas | ✅ Működik | Teljesen kompatibilis |
| No More Heroes | ✅ Működik | Teljesen kompatibilis |
| VRChat | ✅ Működik | Teljesen kompatibilis |
| My Hero Ultra Rumble | ✅ Működik | Teljesen kompatibilis |
| Lollipop Chainsaw RePop | ✅ Működik | Teljesen kompatibilis |

Ez a lista a szerző saját használatából származik. Próbáld ki a saját játékodat, mielőtt rá hagyatkozol.

### Emulátorok és konzoljátékok

Az emulátorok a számítógépeden futnak, és a billentyűzetet, az egeret és a kontrollereket úgy olvassák, mint bármely más program, így a Combo ReMapper ugyanúgy tudja vezérelni őket. Így használják a PCSX2-vel (lásd a fenti listát).

- **Kontrollerkiosztások.** A programban van egy **PS4 kontroller** beállítás és egy kezdő profil, amely a PS4 kontrollert billentyűzetre és egérre képezi le. Kapcsold be a **Beállítások -> Kontroller...** ablakban (alapból ki van kapcsolva).
- **Előbb használd az emulátor saját vezérlését.** A legtöbb emulátornak van beépített billentyű- és kontrollerkiosztó képernyője. A Combo ReMappert arra használd, amit az a képernyő nem tud: egy kombót egy billentyűvé alakít, tart helyetted valamit, vagy gyorsan ismétel.
- **Csak a fent felsorolt emulátorokat próbálták ki.** A PS4-emulátorokat és más újabb emulátorokat még nem próbálták ki, ezért teszteld a sajátodat, és számíts rá, hogy a **Célprogram** nevét és a **bemeneti módot** módosítanod kell.
- **Játékok, amelyek a tiéid.** Csak olyan játékokkal és emulátorokkal használd, amelyeket használhatsz, és tartsd be az emulátor és a játék szabályait.

### Csaló elleni védelem

A bemeneti szkripteket minden játék csaló elleni védelme másképp kezeli, és egyes játékok akkor is kitiltják az átalakító eszközöket, ha kisegítő célra használják őket.

- Sok indie játék, régebbi cím és csaló elleni védelem nélküli játék általában rendben van.
- Az Easy Anti-Cheat, BattlEye vagy kernel módú védelmet használó játékok észlelhetik a szkriptet.
- A versenyző online játékok, például a Valorant, az Apex Legends, a Fortnite és a PUBG általában minden bemenet-átalakítást kitiltanak.

Mielőtt új játékkal használod:

1. Nézd meg, hogy a játék hivatalosan támogatja-e a kisegítő célú átalakító eszközöket.
2. Olvasd el a játék csaló elleni szabályzatát.
3. Ha tudsz, próbáld ki nem rangsorolt vagy nem versenyző fiókon.
4. Kérdezd meg a kisegítő közösséget az adott címről.

### Ha a játék nem veszi figyelembe a billentyűket

- Próbálj ki másik **bemeneti módot** (Játék, Klasszikus vagy Hibrid) a Beállításokban vagy a tálcamenüben (Továbbiak -> Bemeneti mód).
- Futtasd a programot **rendszergazdaként**, ha a játék vagy az emulátor rendszergazdaként fut.
- Növeld az **Extra leütési időt** a Beállításokban, ha a rövid koppintások kimaradnak.
- Ellenőrizd, hogy a **Célprogram** neve a játék valódi programneve.

## Alapértelmezett gyorsbillentyűk

| Gyorsbillentyű | Művelet |
| --- | --- |
| `F6` | Az Y-tengely egérzár ki- és bekapcsolása |
| `F7` | Az állapotdoboz megjelenítése vagy elrejtése |
| `F8` | Vész: az átalakító ki- és bekapcsolása, és minden lenyomva tartott billentyű elengedése |

Mindhármat megváltoztathatod a Beállításokban. A kész balkezes profilok az `F2`-t használják vészleállításra és az `F1`-et a puskalaphoz.

Amíg az átalakító **ki van kapcsolva**, csak a vészleállító billentyű, az állapotdoboz billentyűje (`F7`) és az ablakbillentyű (`F12`) reagál. Minden más billentyű, az `F6`, a puskalap-billentyű, a lapbillentyűk és a billentyűzetes egér billentyűi is, szabad, és a megszokott módon a játékhoz megy.

**Az állapotdoboz** (az F7 megjeleníti vagy elrejti) a *REMAPPER: ACTIVE* vagy *REMAPPER: DISABLED* feliratot mutatja. Alatta soronként felsorol mindent, ami magától fut: pontot (●) a bekapcsolt Toggle sorokhoz, és dupla nyilat (») az ismétlődő Turbo vagy TglTurbo sorokhoz. Minden sor a sor megjegyzését mutatja, vagy a billentyűt és azt, hogy mit küld, ha nincs megjegyzése. Amikor egy sor lefut, a doboz egy pillanatra a nevét is felvillantja. A listát kikapcsolhatod a **Beállítások -> Testreszabás...** ablakban (*Az állapotdobozban listázza a futó kapcsolókat és turbókat*).

---

## Biztonság

- **Vészleállító billentyű.** Egyszerre ki- és bekapcsolja az egész átalakítót, és elenged minden lenyomva tartott billentyűt. Alapból F8, a kész balkezes profilokban F2. Nem hagyható üresen.
- **Kikapcsolva azt jelenti: kikapcsolva.** Amíg az átalakító ki van kapcsolva, egyetlen billentyűdet sem fogja el: minden kiváltóbillentyű, a görgetéskattintás-billentyű, az Y-tengely zárolás billentyűje, a lap- és puskalap-billentyűk, valamint a billentyűzetes egér és az egygombos vezérlés billentyűi egyenesen a játékhoz vagy a programhoz mennek, mint egy hagyományos billentyűzeten. Csak a vészleállító billentyű, az állapotdoboz billentyűje és az ablakbillentyű marad aktív, hogy visszakapcsolhasd. Ha az Y-tengely zár be volt kapcsolva, elengedi. (A 9.7-es és korábbi verziókban a billentyűket ilyenkor is elfogta és eldobta, ezért zároltnak tűntek.)
- **Elengedés fókuszvesztéskor.** Amikor elváltasz a játékról (Alt+Tab, összeomlás, kicsinyítés), a lenyomva tartott billentyűk, kapcsolók és automatikus ismétlések leállnak, így semmi nem ragad be. Ehhez Célprogram kell, és a Speciális beállításokban kikapcsolható.
- **Beragadt módosítók elengedése.** Ha a Windows szerint a Ctrl, a Shift, az Alt vagy a középső egérgomb le van nyomva, miközben nincs rajta az ujjad, és a program sem tart semmit, a program rövid idő után elengedi, és egy sort ír a naplóba. A beragadt Ctrl vagy középső gomb miatt nyit meg egy sima kattintás hivatkozást új lapon.
- **Kilépés.** A program bezárása elenged minden billentyűt, amelyet tartott.
- **Kombók ellenőrzése** (tálcamenü, Több) elgépeléseket és hibákat keres a soraidban.
- **Egyjátékos használat.** Ne használd online vagy versenyjátékokban.

## Hibaelhárítás

| Probléma | Mit próbálj |
| --- | --- |
| A program nem csinál semmit, vagy csak egy tálcaikont mutat (gyakran másik számítógépen) | 1. Győződj meg róla, hogy **AutoHotkey v2** (nem v1), és hogy a szkript egy normál mappában van, nem egy zip fájlban. 2. Fogadd el a Windows kérdését (UAC), amikor rendszergazdai jogot kér; ha nem tudod, indítsd `/noadmin` kapcsolóval, vagy állítsd a `RunAsAdmin=0` értéket a `remapper_global.ini` fájlban. 3. Ha megjelenik egy *indítási probléma* ablak, küldd el a szövegét. 4. Ellenőrizd, hogy a vírusirtód nem blokkolta-e. |
| A billentyűk nem csinálnak semmit a játékban | Ellenőrizd a **Célprogram** nevét a Feladatkezelőben, futtasd a programot rendszergazdaként, vagy próbálj ki másik bemeneti módot. |
| Egy billentyű egyáltalán nem csinál semmit | Lehet, hogy egy másik sor, a vészleállító billentyű vagy egy másik gyorsbillentyű már használja. A **Kombók ellenőrzése** megmondja. |
| A billentyűk az átalakító kikapcsolása után is blokkoltnak tűnnek | Frissíts a 9.8-as vagy újabb verzióra. A 9.7-es és korábbi verziókban a billentyűket kikapcsolt átalakítónál is elfogta a program. Ha a 9.8-ban is előfordul, nézd meg, hogy az állapotdoboz a *REMAPPER: DISABLED* feliratot mutatja-e, majd használd a tálcamenü -> Továbbiak -> **Diagnosztika másolása** pontot, és illeszd be az eredményt egy hibajelentésbe. |
| Egy kapcsoló nem működik töltőképernyő vagy átvezető jelenet után | Frissíts a 9.9-es vagy újabb verzióra. A kapcsoló most 0,3 másodpercenként újra megnyomja a billentyűit. Ha a játék így is figyelmen kívül hagyja, csökkentsd a **Kapcs. frissítés (ms)** értékét a Speciális beállításokban, vagy használj egyéni módot `KeepStyle=repress` beállítással (lásd: [Egyéni módok](#egy%C3%A9ni-m%C3%B3dok)). |
| Az időzített kérések vagy a rövid koppintások kimaradnak | Növeld az **Extra leütési időt** a Beállításokban. |
| Egy lenyomva tartott billentyű beragadt | Nyomd meg a vészleállító billentyűt. |
| Egy sima bal kattintás új lapon nyit meg hivatkozásokat (például Chrome-ban) | Valószínűleg beragadt egy Ctrl, Shift vagy a középső gomb. Nyomd meg a vészleállító billentyűt. A 9.6-os verzió óta a program magától is elengedi a beragadt módosítókat egy pillanat után. Ha mégis előfordul, használd a tálcamenü -> Továbbiak -> **Diagnosztika másolása** pontot, amíg történik, és illeszd be az eredményt egy hibajelentésbe. |
| A program nem indul el a Windowsszal | Pipáld be a Beállításokban az **Automatikus indítás a Windows indulásakor** jelölőnégyzetet (azonnal érvényesül, és megmondja, hogyan állította be). Utána nyisd meg a tálcamenü -> Továbbiak -> **Naplófájl megnyitása** pontot, és keresd az „Auto-start:” kezdetű sorokat. Újraindítás után a naplóban szerepelnie kell a „started by Windows auto-start” szövegnek. A Feladatütemezőben is megnézheted a `ComboReMapper_AutoStart` feladatot. Ha a napló szerint az ütemezett feladat nem hozható létre, küldd el ezeket a sorokat egy hibajelentésben. |
| A varázsló nem jelenik meg | Nyisd meg a tálcamenüből. A **Ne kérdezd újra** gomb megnyomása után nem jelenik meg indításkor. |
| A program rossz nyelven van | Válaszd ki a nyelvet a Beállításokban vagy a tálcamenüben. |
| Valami elromlott | Tálcamenü -> Továbbiak -> **Diagnosztika másolása**, majd illeszd be az eredményt, amikor segítséget kérsz. |

A program a hibákat és azt, hogy mi futott le, a szkript melletti `combo_remapper.log` fájlba írja (a Speciális beállításokban ki- és bekapcsolható). A tálcamenü -> Továbbiak -> **Naplófájl megnyitása** megmutatja.

## A program által használt fájlok

| Fájl vagy mappa | Cél |
| --- | --- |
| `Combo_ReMapper_9_10.ahk` | A program. |
| `Combo_ReMapper_9_10.exe` | Ugyanaz a program, lefordítva. |
| `profiles\` | Profilonként vagy lapként egy `.ini` fájl. |
| `lang\` | További nyelvek `.po` fájlként, és az exportált sablon. |
| `profiles\_backups\` | A profiljaid korábbi változatai (lásd: [Biztonsági mentések, profiltár és frissítések](#biztons%C3%A1gi-ment%C3%A9sek-profilt%C3%A1r-%C3%A9s-friss%C3%ADt%C3%A9sek)). |
| `modes\` | Egyéni módok, egy `.ini` fájl módonként (lásd: [Egyéni módok](#egy%C3%A9ni-m%C3%B3dok)). |
| `remapper_global.ini` | Az egész programra érvényes beállítások, például a nyelv, a megjelenés, a Futtatás rendszergazdaként és a naplózás. |
| `combo_remapper.log` | Hibák és hogy mi futott le. Körülbelül 250 KB után új fájlt kezd. |

Ha a szkript saját mappájába nem lehet írni (például Program Files vagy védett mappa), a program ezeket a fájlokat a `%AppData%\ComboReMapper` mappában tartja, és oda másolja a meglévő profiljaidat.

## Rejtett témák

A Combo ReMapper-ben két titkos színtéma van. Mindegyiket egy kis képernyőn megjelenő feladvány megnyerésével lehet feloldani, ez a **kiber konzol**. Csak egér kell hozzá, és semmit nem kell lenyomva tartani.

| Téma | Kinézet | Hogyan oldd fel |
| --- | --- | --- |
| **Cyber Red** | Majdnem fekete háttér, meleg törtfehér szöveg, piros, narancs és kék kiemelések | Nyisd meg a **Beállításokat**, és kattints a bal alsó sarokban lévő ⚡ jelre. Nyerj meg egy 5 lépéses mintát. |
| **Cyber Yellow** | Sötét ibolya háttér, neonsárga szöveg, ciánkék és rózsaszín kiemelések | Nyisd meg a **Speciális beállításokat**, és kattints a **Kész** gomb melletti ◈ jelre. Nyerj meg egy 6 lépéses mintát. |

**A kiber konzol.** Megnyílik egy kis ablak négy nagy gombbal. Amíg azt írja, hogy FIGYELD, a gombok véletlenszerű mintában felvillannak. Amikor azt írja, hogy ISMÉTELD, kattints ugyanazokra a gombokra ugyanabban a sorrendben. Egy rossz gomb HOZZÁFÉRÉS MEGTAGADVA üzenetet és új mintát ad, az **ÚJRAJÁTSZÁS** pedig újra megmutatja a mintát. Ha nyersz, lejátszódik egy rövid indítási animáció, és bekapcsol a téma. Ezután a téma ott marad a főablak témalistájában, újraindítás után is.

Amíg valamelyik kiber téma be van kapcsolva, az állapotdoboz a téma színeivel *KIBER MÓD: BE* vagy *KIBER MÓD: KI* feliratot mutat, a feliratok pedig néhány másodpercenként egy pillanatra felvillannak.

> **Ez csak egy szórakoztató projekt.** A témák semmilyen céggel vagy márkával nem állnak kapcsolatban, egyikük sem szponzorálja vagy támogatja őket.

## Újdonságok

### 9.10

- **Új: keret nélküli játékablak**, saját játék-, méret- és monitorválasztással. Lásd: [Keret nélküli ablak](#keret-n%C3%A9lk%C3%BCli-ablak).

### 9.9

- **Új: profilok biztonsági mentése.** Minden profilt lemásol a program, mielőtt felülírná, és visszaállíthatsz egy korábbi változatot.
- **Új: kombó rögzítése időzítéssel.** Pipáld be az Az Auto az időzítést is rögzíti négyzetet, majd nyomd meg egy sor Auto gombját
- **Új: profiltár.** Kész profilokat importálhatsz a projektből a GitHubról.
- **Új: frissítések keresése.** A program naponta egyszer megnézi, van-e újabb kiadás. Kikapcsolható. Lásd: [Biztonsági mentések, profiltár és frissítések](#biztons%C3%A1gi-ment%C3%A9sek-profilt%C3%A1r-%C3%A9s-friss%C3%ADt%C3%A9sek).
- **Új: saját frissítési és profiltár-forrás** (bármely GitHub-projekt), valamint egy `CODE_DOCUMENTATION.txt` fájl, amely elmagyarázza, hogyan épül fel a szkript.
- **Javítva: a Toggle billentyűk nem működtek töltőképernyő vagy átvezető jelenet után.** A kapcsoló most 300 ezredmásodpercenként újra megnyomja a billentyűit, amíg be van kapcsolva, és egyszer elengedi, majd újra megnyomja őket, amikor a játék ablakának mérete vagy helye megváltozik. Lásd: [Kapcsoló frissítése](#kapcsol%C3%B3-friss%C3%ADt%C3%A9se).
- **Új: egyéni módok.** Saját módokat adhatsz hozzá egy kis `.ini` fájllal a `modes` mappában, a szkript szerkesztése nélkül. Lásd: [Egyéni módok](#egy%C3%A9ni-m%C3%B3dok).
- **Új:** Speciális beállítások -> **Kapcs. frissítés (ms)**, és tálcamenü -> Továbbiak -> **Módok mappájának megnyitása**.

### 9.8

**Javítva: az átalakító kikapcsolása nem szabadította fel a billentyűket.** A 9.7-es és korábbi verziókban az átalakító kikapcsolása a vészleállító billentyűvel csak azt érte el, hogy a billentyűk nem csináltak semmit: a program minden kiváltóbillentyűt még mindig elfogott, majd eldobta a leütést, így a játék nem kapta meg, és a billentyűk zároltnak tűntek.

A 9.8-tól kezdve az átalakító kikapcsolása tényleg elengedi a billentyűket:

- Minden kiváltóbillentyű, a görgetéskattintás-billentyű, az Y-tengely zárolás billentyűje, a lapbillentyűk, a puskalap-billentyű, a billentyűzetes egér billentyűje és az egygombos vezérlés billentyűje felszabadul, és a megszokott módon működik.
- A vészleállító billentyű, az állapotdoboz billentyűje (`F7`) és az ablakbillentyű (`F12`) aktív marad, így mindig vissza tudod kapcsolni.
- Ha az Y-tengely zár be volt kapcsolva, elengedi.
- A profilváltás, a mentés, valamint a **Vál.** és az **Auto** gomb használata kikapcsolt átalakítónál nem kapcsolja vissza véletlenül a billentyűket.
- Az átalakító bekapcsolásakor minden billentyű újra bekötődik.

## Névjegy

Készítette: **Dani**.

Dani mozgássérült, és azért készíti ezeket az eszközöket, hogy a játékokat és programokat könnyebb legyen játszani és használni, Daninak és másoknak.

Ezt a programot MI (a Claude, az Anthropic terméke) segítségével írták. Dani találta ki az ötletet, és döntötte el, hogyan működjön és mit csináljon; a kódot az MI írta. Ezt nyíltan kimondjuk, hogy az emberek tudják, hogyan készült a szoftver, és hová jelentsék a hibát, ha elromlik.
