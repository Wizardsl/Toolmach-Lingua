**English** | [Русский](README.ru.md)

# Toolmach Lingua

**On-screen text translator for Windows**

User guide

Program version: 0.19.3  
Website: https://toolmach.click  
Author's email: toolmachlingua@gmail.com

## Download

Download the portable archive `Toolmach_0.19.3_portable.zip` from the [Releases](../../releases/latest) page.

## Contents

1. [What the program does](#1-what-the-program-does)
2. [System requirements](#2-system-requirements)
3. [How to start the program](#3-how-to-start-the-program)
4. [First start](#4-first-start)
5. [Choosing languages](#5-choosing-languages)
6. [How to translate text: step by step](#6-how-to-translate-text-step-by-step)
7. [Ways to select text](#7-ways-to-select-text)
8. [Translation window](#8-translation-window)
9. [Program menu](#9-program-menu)
10. [Colors and your own color schemes](#10-colors-and-your-own-color-schemes)
11. [Pause](#11-pause)
12. [Program updates](#12-program-updates)
13. [File check](#13-file-check)
14. [Where data is stored](#14-where-data-is-stored)
15. [Resetting the settings](#15-resetting-the-settings)
16. [Moving to another computer or a USB drive](#16-moving-to-another-computer-or-a-usb-drive)
17. [How to remove the program](#17-how-to-remove-the-program)
18. [If something does not work](#18-if-something-does-not-work)
19. [Additional features](#19-additional-features)
20. [Author and license](#20-author-and-license)

## 1. What the program does

Toolmach Lingua translates text right from your screen. It does not matter
where the text is: in a game, a browser, a PDF, a picture or the window
of any program. It can even be text that cannot be selected and copied.

How it works:
1) you press the translation key (\~ by default);
2) you draw a frame around a piece of the screen with text;
3) a window with the translation appears next to it.

Key points:
- 17 languages, from any language to any other.
- Once the languages are downloaded, translation works offline.
- The program is portable: no installation and no administrator
   rights are needed.
- No telemetry: the program sends nothing about you.
- All files and settings stay in the program folder only.

Languages: English, Русский, Українська, Deutsch, Français, Español, Italiano,
Português, Polski, Čeština, Türkçe, Bahasa Indonesia, Tiếng Việt,
中文 (简体), 日本語, 한국어, العربية.

## 2. System requirements

- Windows 10 or Windows 11, 64-bit (x64).
- About 300 MB of disk space for the program itself (including the
   built-in Python helper) and about 400 MB for each downloaded
   language (translation in both directions).
- Internet is needed only to download languages and updates and to
   check files. Translation itself works offline.
- Online translation via DeepL or Google needs
   the internet (see section 19.4).

## 3. How to start the program

Step 1. Extract the archive.
   Right-click the downloaded archive Toolmach_..._portable.zip →
   "Extract All…" → "Extract".
   Do not run the program straight from the archive: it will not be
   able to save settings or download languages.

Tip: extract it to a convenient folder, for example
   C:\Programs\Toolmach, or to a USB drive. You can move the whole
   folder later.

Step 2. Open the Toolmach folder and run Toolmach.exe
   (icon: a green circle with a white letter "T").
   Do not touch or delete the other files in the folder: the program
   needs them.

Step 3. If Windows shows a blue window "Windows protected your PC":\
   the program has no paid digital signature, so Windows does not
   know it yet. Click "More info" → "Run anyway". This window appears
   only on the first start.
   The antivirus scan report for the program is available on
   https://toolmach.click.

## 4. First start

1) The program shows a hint: "To translate text, press \~, then outline the area with the left mouse button."
   and asks: "Create a desktop shortcut?"\
   "Yes" — a shortcut appears on the desktop.\
   "No" — you will start the program from its folder.

2) The program has no main window: it lives in the system tray.
   The tray is the area with small icons in the bottom right corner
   of the screen, next to the clock. Look for a green circle with
   a white letter "T" there.
   If you do not see the icon, click the "^" arrow next to the clock:\
   it may be hidden there. To keep the icon always visible, drag it
   with the mouse from that pop-up onto the taskbar.

3) All settings are in the program menu: RIGHT-click the "T" icon
   in the tray.

## 5. Choosing languages

Before the first translation, choose which language to translate from
and into which language.

1) Right-click the tray icon → "Translation language".
2) "From language" — the language of the text on the screen.
3) "To language" — the language you want to translate into.

Languages that are not downloaded yet are marked "download".
When you choose such a language, the program downloads everything
it needs: text recognition and translation models (about 200 MB per
language). This requires internet. A window with percentages shows
the progress. On the very first download the program also downloads
its built-in translation helper (Python); this happens only once.

Good to know:
- If you choose a language that is already set in the other half
   of the pair, the two languages swap places.
- If there is no direct model for a pair, the program translates
   via English. This happens automatically.
- "Detect text language" — the program detects the language of the
   selected text and offers to switch to it (and to download it if
   it is not downloaded yet).
- "Remove language" (inside "Translation language") removes a
   language you do not need and frees disk space. English cannot be
   removed.

## 6. How to translate text: step by step

1) Press and release the translation key \~. It is the key to
   the left of digit 1, below Esc. The mouse cursor turns into
   a pencil.
2) Move the pencil to the beginning of the text.
3) Hold down the left mouse button and drag a frame so that the text
   is inside.
4) Release the mouse button. A moment later a window with the
   translation appears.
5) To close the translation, click anywhere outside the window or
   press Esc.

Changed your mind? Press Esc: the selection is cancelled.

Tips for a good result:
- Select only the text you need, without extra pictures around it.
- Small text is better enlarged first (for example, Ctrl + mouse
   wheel in a browser) and then selected.
- The text must be in the language chosen in "From language".

## 7. Ways to select text

After pressing the translation key you can select in different ways:

- Left mouse button: hold it, drag a frame, release.

- Right mouse button: hold it — a frame appears at the cursor and
   moves with it. Change its size with the mouse wheel. Release the
   button — translation starts.
   Handy when the text is always the same size (for example, subtitles).

- Mouse wheel (right after pressing the translation key): scrolls
   through the 10 last selected areas. Pick the one you need and press
   any key — it gets translated.

- Double press of the translation key, or holding it for about half
   a second: translates the last area right away. Handy in games
   where dialogs always appear in the same place.

- Esc: cancels the selection.

## 8. Translation window

- Select part of the translation with the left mouse button, as in
   normal text. Ctrl+C copies the selection.
- Right-click (without moving the mouse):\
   on selected text — copies the selection;\
   anywhere else — copies the whole translation.
- Move the window: hold the right mouse button and drag.
   You can also drag the window by its blue title bar.
- Resize: drag an edge or a corner of the window with the left button.
   The next translation opens again in a size that fits the text.
- Close: click outside the window, press Esc or click the cross
   in the title bar.

## 9. Program menu

The menu opens when you right-click the "T" icon in the tray.
Selected items are marked with a check mark. The menu closes when you
click outside it or press Esc. Settings are saved automatically.

- "Interface language" — the language of the program menu and
   windows (17 languages). Changes immediately.

- "Translation language" — "From language", "To language", "Detect text language",
   "Remove language" (see section 5).

- "Translation hotkey" — which key calls the translation:\
   Tilde key \~, Alt + \~, Ctrl + \~ or "Custom key…".
   In the "Custom key" window simply press the key or combination
   you want: up to two modifier keys (Ctrl, Alt, Shift, Win) and one
   main key or mouse button (middle, side buttons).
   The program tells you right away whether the combination fits.
   System combinations (Ctrl+C, Alt+Tab and similar), the left and
   right mouse buttons and Esc cannot be assigned. Letters, digits and
   Space need Ctrl, Alt or Win.\
   "Assign" — save, "Reset to \~" — return the default
   key, "Cancel" — keep the old one.
   A combination already taken by another program cannot be assigned.

- "Translation font size" — the text size in the translation window (8 to 24).

- "Color" — ready-made color schemes for the translation window
   and the selection frame, your own schemes and "Customize colors…"
   (see section 10).

- "Start with Windows" — the program starts by itself when you sign in
   to Windows. If you move the program folder, the path is updated on
   the next start.

- "Toolmach Lingua update" — automatic update checks (once a week or once
   a month) and a manual check (see section 12).

- "Check files (internet required)" — checks the program files (see section 13).

- "About Toolmach Lingua" — version, author, license, components used and
   "User guide" (this guide).

- "Donate" — the page for supporting the author.

- "Exit" — close the program.

## 10. Colors and your own color schemes

Ready-made schemes: menu → "Color" → choose a scheme
(for example, "White background, black text").

Your own schemes: menu → "Color" → "Customize colors…".

The window sets four colors:
- Selection frame — the color of the frame you draw with the mouse;
- Dashed line — the color of the dashes over the frame;
- Translation window background;
- Translation text.

You can set a color in any way:
- type a code in the HEX field (for example, #FFD700);
- type the R, G, B numbers (0 to 255);
- the eyedropper button (a white eyedropper on a blue circle) —
   click anywhere on the screen to take the color from there;
- "Palette…" or a click on the colored square — the standard
   Windows color picker.

The bottom of the window shows right away how the frame and the
translation window will look.

How to create your own scheme:
1) Click "New scheme".
2) Type a name in the "Scheme name" field.
3) Set the colors.
4) Click "Save scheme" — the scheme appears in the
   "My color schemes" list and the window stays open: you can create
   another one or keep editing.
5) "OK" — save, make the scheme current and close the window.

Other buttons:
- "Cancel", the cross or Esc — close the window without
   unsaved changes (what was saved with "Save scheme" stays).
- "Reset to default" — return the four colors of the scheme to the
   standard ones.
- The red trash can next to a scheme — delete that scheme (the
   program asks for confirmation).
- "Delete all" — delete all your schemes.

You can have up to three own schemes. When you try to save a fourth
one, the program offers to replace one of the existing ones.

## 11. Pause

A double click with the left button on the tray icon pauses the
program: the translation key does nothing (handy if a game needs this
key). Another double click turns the program back on.
When you hover the mouse over the icon, the tooltip shows that the
program is paused.

## 12. Program updates

Menu → "Toolmach Lingua update":
- "Automatic update check (internet required)" — the program checks for a new version by
   itself "Once a week" or "Once a month" (your choice).
   Off by default.
- "Check for updates (internet required)" — check right now.

If there is a new version, the program asks for permission, downloads
only the changed files, replaces them and restarts.
Downloaded languages and your settings are kept.
If something goes wrong, the previous version is restored.
Checking and downloading need internet. Nothing about you is sent.

## 13. File check

Menu → "Check files (internet required)".
The program checks its files, translation models and language files
and downloads damaged or missing ones again. Use it if translation
suddenly stopped working or works with errors.
On every start the program also does a quick offline check and tells
you if something is wrong.

## 14. Where data is stored

Everything is in the program folder, next to Toolmach.exe:
- settings.json — your settings;
- toolmach.log — the work log (useful when reporting a bug);
- python, models, tessdata — the translation helper, translation
   models and text recognition files (downloaded automatically);
- LICENSE.txt — the program license;
- THIRD-PARTY-NOTICES.txt — authorship and licenses of third-party
   components (text recognition, translation models and others);
- README_en.txt — this guide (README files in other languages
   lie next to it).

The program does not write to the Windows registry or to the AppData
folder. The only exception is the startup entry, if you turned on
"Start with Windows" yourself.
The texts you translate are not sent anywhere: recognition and
translation run on your computer.
The exception is online translation (see section
19.4): with it, the recognized text is sent to DeepL or Google.

## 15. Resetting the settings

1) Close the program: right-click the icon → "Exit".
2) Delete the settings.json file in the program folder.
3) Start the program again.

All settings return to their defaults, your own color schemes are
deleted. Downloaded languages stay.

## 16. Moving to another computer or a USB drive

Close the program and copy the whole Toolmach folder.
Settings and downloaded languages move with it, nothing has to be
downloaded again. If "Start with Windows" was on, the path is updated on
the first start in the new place.

## 17. How to remove the program

1) If you turned on "Start with Windows", uncheck it in the menu.
2) Close the program: right-click the icon → "Exit".
3) Delete the Toolmach folder and the desktop shortcut (if you
   created it).

The program leaves nothing else on the computer.

## 18. If something does not work

Nothing happens when I press the translation key:
- is the program paused? (see section 11);
- are both languages chosen: "From language" and "To language"?
- another program may have taken the key — choose another one in
   "Translation hotkey";
- is the program running? The "T" icon must be in the tray.

The message "No text found" appears:
- select a larger and more precise area;
- the text must be in the "From language" language; if you do not know
   the language, turn on "Detect text language".

The translation is strange or has errors:
- check that "From language" is set correctly;
- select whole sentences: the translation is more accurate;
- very small or stylized text is recognized worse; enlarge it if
   you can.

A black screen instead of the game:\
the game runs in exclusive full-screen mode, which the program cannot
see. Switch the game to windowed or borderless mode in its graphics
settings. If the game has no such mode, maximize the game window or
use a tool like Borderless Gaming.

A language or an update does not download:\
check the internet connection and try again. Then run
"Check files (internet required)".

Windows or an antivirus does not let the program start:\
see section 3, step 3. The program has no paid signature, so Windows
does not recognize it. If the antivirus deleted a file, restore it
from quarantine, add the program folder to the exclusions and then
run "Check files (internet required)".

The program does not save settings or download languages:\
it is running straight from the archive or from a folder where it
cannot write (for example, C:\Program Files). Extract it to a normal
folder (see section 3).

Error details are written to the toolmach.log file next to the
program.

## 19. Additional features

19.1. Screenshot
----------------

Menu → "Screenshot" → "Take screenshot", or the PrtScr key
(you can choose another one in "Screenshot hotkey").

1) The screen freezes. Draw an area with the left mouse button;\
   its size is shown in the corner of the frame.
2) The frame can be moved and resized by the handles on its edges
   and corners.
3) To the right of the frame are the tools: pencil, line, arrow,
   rectangle, marker (each with its own color), text, bubble,
   "Translate area", filled rectangle and oval, blur and pixelate
   (to hide data on the screenshot).
4) Below the frame: "Close" (Esc), "Print" (Ctrl+P),
   "Copy" (Ctrl+C), "Save" as PNG, JPEG or BMP (Ctrl+S)
   and "Undo" (Ctrl+Z).
Ctrl+A selects the whole screen.

What you have drawn can be edited: click an object with no tool
selected to move it, resize it or change its color. Double-click
a text or a bubble to edit its text. Delete removes the object.
With Shift, a line or an arrow snaps to 45°, and filled shapes
become a square or a circle.

Speech bubbles: six shapes — speech, caption, thought, thought oval,
shout, whisper. Drag the yellow handle to move the tail; drag the
blue circle to move the text inside the bubble. Shape, fill, border,
font and text color are set in the "Bubble" panel. Until you
choose a text color, the text is black or white, whichever is easier
to read on the fill.

Translation on a screenshot: while a screenshot is open, the
translation key \~ turns on "Translate area". Draw around the
text on the screenshot and a translation window appears. The
"Paste onto screenshot" button in its title bar covers the area with
a patch showing the translation. The patch is edited like a bubble.

19.2. Live translation
----------------------

Translates an area where the text keeps changing: subtitles, game
dialogue, chat messages. You do not need to press the translation
key for every phrase.

1) Press F9 or Menu → "Live translation" → "Start live translation".
2) Draw around the area with text. A green frame stays around it.
3) When the text in the area changes, the translation window
   updates by itself.

Above the frame there is a tab with the "Pause" and
"Stop live translation" buttons. You can also stop by pressing the live
translation key again or by closing the translation window. The
translation window can be dragged to any convenient place.
If the window with the text gets covered by another window or
minimized, live translation pauses by itself and resumes when the
window is visible again.

"Check frequency": "Twice a second", "Once a second" (default)
or "Every 2 seconds". The more often, the faster the translation,
but the higher the load on the computer. The dot on the tab blinks
at every check.
Normal translation and screenshots work as usual during live
translation.

19.3. Text recognition: Windows OCR
-----------------------------------

Menu → "Text recognition": "Tesseract (built-in)" (default) or "Windows OCR".
Windows OCR is built into Windows 10 and 11 and reads Chinese,
Japanese and Korean better, as well as small and colored text in
games. The choice applies to normal translation, live translation and
translation on a screenshot.

Windows OCR needs the text recognition package for the language you
translate from: Windows Settings → Time & language → Language →
"Add a language" → choose the language → "Install". The "Optical
character recognition" option must be turned on.
If the package is missing, Tesseract recognizes the text and the
program shows a hint with the "Open language settings" button.

An icon in the title bar of the translation window shows how the text
was recognized (hover the mouse over it to see a hint).

19.4. Online translation: DeepL and Google
------------------------------------------

Translation via DeepL or Google with your own API key. It is usually
more accurate than offline translation, especially for long phrases.
It is off by default.

Important: with online translation, the recognized text is sent to
DeepL or Google over the internet. The key owner — you — pays for
the translation. The program warns you about this the first time
you turn it on.

How to turn it on:
1) Menu → "Online translation" → "Keys…".
2) Paste a DeepL or Google key, press "Check", then
   "Save". The same window says where to get a key.
3) Menu → "Online translation" → "DeepL" or "Google".

Terms as of 15.12.2026 (may change):
- Google — 500,000 characters a month free, then $20 per 1 million.
   A Google Cloud account with billing details is required.
- DeepL — a new key: 1,000,000 characters free once, then paid.
   An old API Free key (ending in ":fx") — 500,000 characters
   a month.
One line of game dialogue is 50–150 characters. The same text is not
sent twice.

Keys are stored encrypted in settings.json and work only on this
computer and in this Windows user account. After moving the folder,
the keys must be entered again.

If something goes wrong, the program translates offline as usual:
- the letter "D" or "G" in the title bar of the translation window
   means the service translated the text;
- a crossed-out letter — the key was not accepted or the character
   limit ran out; a hint appears with the "Switch to offline"
   and "Keys…" buttons, and the menu shows a red
   "key not accepted" mark next to the service;
- a crossed-out cloud — no internet or a service error.
To go back to offline translation: Menu → "Online translation" →
"Offline (built-in)".

## 20. Author and license

- Author: Wizardsl
- Email: toolmachlingua@gmail.com
- Website: https://toolmach.click

Found a bug or have an idea? Write an email and, if possible, attach
the toolmach.log file and a screenshot.

The program is free, including for work and commercial use.
You may share the unmodified archive free of charge; selling or
modifying the program is not allowed.
The full license text is in the LICENSE.txt file in the program
folder. Authorship and licenses of third-party components are in the
THIRD-PARTY-NOTICES.txt file. You can read the same in the
"About Toolmach Lingua" menu, tabs "License" and "Software used".

Copyright © 2026–2027 Wizardsl

Project Toolmach Lingua

## Support the project

Toolmach Lingua is free. If it is useful to you, you can support the author:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/wizardsl)
[![PayPal](https://img.shields.io/badge/PayPal-Donate-00457C?logo=paypal&logoColor=white)](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=wizard.give@gmail.com&currency_code=USD)
[![ЮMoney](https://img.shields.io/badge/%D0%AEMoney-Donate-8B3FFD?logo=yoomoney&logoColor=white)](https://yoomoney.ru/to/4100115040700492)
![USDT TRC20](https://img.shields.io/badge/USDT-TRC20-26A17B?logo=tether&logoColor=white)
![USDT TON](https://img.shields.io/badge/USDT-TON-0098EA?logo=ton&logoColor=white)

**USDT, TRC20 network (Tron):**  
`TSUsZvQ3Zk8VxjFyZE7PPsbK7p25cwiWuY`

**USDT, TON network:**  
`UQAhBJxThl9CEBkLzVHEM9bbrZ-_G18o5d3uhsodaoi5hKzj`

> Send only USDT and only in the network shown. Coins sent in another network will be lost.

## Antivirus check

VirusTotal report for the archive:

[![VirusTotal](https://img.shields.io/badge/VirusTotal-report-394EFF?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/46dfa12f8ed899b93662d55bf33655d3a3e8d4960250983029577cf168d192f2)

File: `Toolmach_0.19.3_portable.zip`  
SHA-256: `46dfa12f8ed899b93662d55bf33655d3a3e8d4960250983029577cf168d192f2`

Check the hash in PowerShell:

```powershell
Get-FileHash .\Toolmach_0.19.3_portable.zip -Algorithm SHA256
```
