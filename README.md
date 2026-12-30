**English** | [Русский](README.ru.md)

# Toolmach Lingua

**On-screen text translator for Windows**

User guide

Program version: 0.23.4  
Website: https://toolmach.click  
Author's email: toolmachlingua@gmail.com

## Download

Download the portable archive `Toolmach_0.23.4_portable.zip` from the [Releases](../../releases/latest) page.

## Contents

1. [What the program does](#1-what-the-program-does)
2. [System requirements](#2-system-requirements)
3. [How to start the program](#3-how-to-start-the-program)
4. [First start](#4-first-start)
5. [Choosing languages](#5-choosing-languages)
6. [Translating a screen area: step by step](#6-translating-a-screen-area-step-by-step)
7. [Ways to select text](#7-ways-to-select-text)
8. [Translation window](#8-translation-window)
9. [Screenshot](#9-screenshot)
10. [Live translation](#10-live-translation)
11. [Chat reply translation](#11-chat-reply-translation)
12. [Text recognition: Tesseract and Windows OCR](#12-text-recognition-tesseract-and-windows-ocr)
13. [Online translation: DeepL and Google](#13-online-translation-deepl-and-google)
14. [Program menu](#14-program-menu)
15. [Colors and your own color schemes](#15-colors-and-your-own-color-schemes)
16. [Themes and the Catish language](#16-themes-and-the-catish-language)
17. [Pause](#17-pause)
18. [Program updates](#18-program-updates)
19. [File check](#19-file-check)
20. [Where data is stored](#20-where-data-is-stored)
21. [Resetting the settings](#21-resetting-the-settings)
22. [Moving to another computer or a USB drive](#22-moving-to-another-computer-or-a-usb-drive)
23. [How to remove the program](#23-how-to-remove-the-program)
24. [If something does not work](#24-if-something-does-not-work)
25. [Author and license](#25-author-and-license)

## 1. What the program does

Toolmach Lingua translates text right from your screen. It does not matter
where the text is: in a game, a browser, a PDF, a picture or the window
of any program. It can even be text that cannot be selected and copied.

Main features:

- Translating a screen area — press the translation key, draw around
   the text with the mouse, and a window with the translation appears
   next to it (sections 6–8).

- Screenshot — a screenshot of an area with drawing, arrows, speech
   bubbles, blur and translation right on the screenshot; copy, print
   and save to a file (section 9).

- Live translation — the program watches an area by itself and
   translates the text as soon as it changes: subtitles, game
   dialogue, chat (section 10).

- Chat reply translation — write in your own language, and the other
   person gets a translation (section 11).

- Two ways to recognize text — the built-in Tesseract and Windows
   OCR, which reads Chinese, Japanese, Korean and small text better
   (section 12).

- Online translation via DeepL or Google with your own key —
   optional, usually more accurate for long phrases (section 13).

Default keys (any of them can be changed in the menu):
- \~ — translate an area;
- PrtScr — screenshot;
- F9 — live translation (on and off);
- F8 — chat reply translation.
The same combination cannot be assigned to two features.

Also:
- 17 languages, from any language to any other.
- Once the languages are downloaded, translation works offline.
- The program is free, including for work.
- The program is portable: no installation and no administrator
   rights are needed.
- No telemetry: the program sends nothing about you.
- All files and settings stay in the program folder only.
- No sign-up, no account.

Languages: English, Русский, Українська, Deutsch, Français, Español, Italiano,
Português, Polski, Čeština, Türkçe, Bahasa Indonesia, Tiếng Việt,
中文 (简体), 日本語, 한국어, العربية.

## 2. System requirements

- Windows 10 or Windows 11, 64-bit (x64).
- About 330 MB of disk space for the program itself (including the
   built-in Python helper) and 150 to 500 MB for each downloaded
   language (translation in both directions).
- Internet is needed only to download languages and updates and to
   check files. Translation itself works offline.
- Online translation via DeepL or Google needs
   the internet (see section 13).

## 3. How to start the program

Step 1. Extract the archive.
   Right-click the downloaded archive Toolmach_..._portable.zip →
   "Extract All…" → "Extract".
   Do not run the program straight from the archive: it will not be
   able to save settings or download languages.

Tip: extract the archive to any convenient folder on any drive,
   for example C:\Programs\Toolmach, or to a USB drive. You can move
   the whole folder later.

Step 2. Open the Toolmach folder and run Toolmach.exe
   (icon: a green circle with a white letter "T").
   Do not touch or delete the other files in the folder: the program
   needs them.

Step 3. If Windows shows a blue window "Windows protected your PC":\
   the program has no digital signature (a signature costs quite
   a lot of money), so Windows does not know it. Click "More info" →
   "Run anyway". This window appears only on the first start.
   The antivirus scan report (VirusTotal) is on the main page of the
   website, in the download block:\
   https://toolmach.click/en/#download

## 4. First start

1) The program shows a hint: "To translate text, press \~, then outline the area with the left mouse button."
   and asks: "Create a desktop shortcut?"\
   "Yes" — a shortcut appears on the desktop.\
   "No" — you will start the program from its folder: the
   Toolmach.exe file (a green circle with a white letter "T").

2) The program has no main window: it lives in the system tray.
   The tray is the area with small icons in the bottom right corner
   of the screen, next to the clock. Look for a green circle with
   a white letter "T" there.
   If you do not see the icon, click the "^" arrow next to the clock:\
   it may be hidden there. To keep the icon always visible, drag it
   with the mouse from that pop-up onto the taskbar.

3) All features and settings are in the program menu: RIGHT-click
   the "T" icon in the tray (see section 14).

## 5. Choosing languages

Before the first translation, choose which language to translate from
and into which language.

1) Right-click the tray icon → "Translation language".
2) "From language" — the language of the text on the screen.
3) "To language" — the language you want to translate into.

Languages that are not downloaded yet are marked "download".
When you choose such a language, the program downloads everything
it needs: text recognition and translation models (150 to 500 MB
of disk space per language, depending on the language).
This requires internet. A window with percentages shows the progress.
On the very first download the program also downloads its built-in
translation helper (Python); this happens only once.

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

The chosen languages apply to all features: translating an area,
translation on a screenshot and live translation.

"To language" also has "Catish" (see section 16).

## 6. Translating a screen area: step by step

1) Press and release the translation key \~. It is the key to
   the left of digit 1, below Esc. The mouse cursor turns into
   a pencil.
   You can choose another key in the menu → "Translation hotkey".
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

If the text in one place changes by itself (subtitles, chat), live
translation is more convenient (section 10).

## 8. Translation window

- Where the window appears: below the selected text. If there is not
   enough room below, it appears above the text, and if there is no room
   there either, to the right or to the left.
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

Icons in the title bar show how the text was recognized (section 12)
and who translated it — the offline model, DeepL or Google
(section 13). Hover the mouse over an icon to see a hint.

## 9. Screenshot

How to take a screenshot: the PrtScr key or Menu → "Screenshot" →
"Take screenshot". You can choose another key in the menu →
"Screenshot" → "Screenshot hotkey".

1) The screen freezes. Draw an area with the left mouse button;\
   its size is shown in the corner of the frame.
2) The frame can be moved and resized by the handles on its edges
   and corners.
3) To the right of the frame are the tools: pencil, line, arrow,
   rectangle, marker (each with its own color), text, bubble,
   "Translate area", filled rectangle and oval, blur and pixelate
   (to hide data on the screenshot).
   At the bottom of the panel: "Undo" (Ctrl+Z) and the eraser:\
   click or swipe over an object to delete it.
4) Below the frame: "Close" (Esc), "Print" (Ctrl+P),
   "Copy" (Ctrl+C) and "Save" as PNG, JPEG or BMP (Ctrl+S).\
   "Copy" copies the screenshot of the selected area; then
   paste it into a chat or document with Ctrl+V.
Ctrl+A selects the whole screen.
Arrow keys move the frame by 1 pixel, Shift + arrow resizes it.
If a drawn object is selected, the arrows move that object.

Previous areas: the program remembers the last 10 screenshot areas,
even after a restart.

- The mouse wheel right after PrtScr scrolls through them; the number
   is shown at the frame. You can scroll until you touch the frame or
   choose a tool.

- Double press of PrtScr selects the last area right away. Handy when
   you need many screenshots of the same place, for example video
   frames.

If you have chosen your own screenshot key, double-press that key.

Editing what you have drawn: click an object with no tool selected
to move it, resize it or change its color. Double-click a text or
a bubble to edit its text. Delete removes the object. With Shift,
a line or an arrow snaps to 45°, and filled shapes become a square
or a circle.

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

## 10. Live translation

Translates an area where the text keeps changing: subtitles, game
dialogue, chat messages. You do not need to press the translation
key for every phrase.

1) Press F9 or Menu → "Live translation" → "Start live translation".
2) Draw around the area with text. A green frame stays around it.
3) When the text in the area changes, the translation window
   updates by itself.

Above the frame there is a tab with the "Pause" and
"Stop live translation" buttons. To stop, press the live translation key
again or close the translation window. The translation window can be
dragged to any convenient place.
If the window with the text gets covered by another window or
minimized, live translation pauses by itself and resumes when the
window is visible again.

"Check frequency": "Twice a second", "Once a second" (default)
or "Every 2 seconds". The more often, the faster the translation,
but the higher the load on the computer. The dot on the tab blinks
at every check.
You can choose another key in the menu → "Live translation" →
"Live translation hotkey".
Normal translation and screenshots work as usual during live
translation.

## 11. Chat reply translation

Write in your own language, and the other person gets a translation.

1) Click the chat field where you usually type messages.
2) Press the reply hotkey (F8 by default). The “Reply” window opens.
3) Write in your language: the translation appears below.
4) Press Enter: the translation is pasted into the chat field. Toolmach
   does not send it — send the message yourself.

Choose the languages at the bottom of the window: “From language” is the
one you write in, “To language” is the one the other person reads. A
language marked “download” is downloaded as soon as you choose it. The
language pair you choose here is used only for chat replies. The
language pair for screen translation does not change.

Shift + Enter starts a new line, Esc closes the window without pasting.

If the translation was not pasted, it is already copied: click the chat
field and press Ctrl + V. It replaces whatever you copied before.

You can choose another hotkey in the menu: “Chat reply translation →
Reply hotkey”.

If the game runs in full screen, set the same resolution in its settings
as your monitor has. The screen may flicker once when you translate,
this is normal. If the game shrinks to a window or you see a black
screen instead of it, switch it to windowed or borderless window mode.

## 12. Text recognition: Tesseract and Windows OCR

Before translating, the program recognizes the text in the picture.
The method is chosen in the menu → "Text recognition":
- "Tesseract (built-in)" (default) — built-in recognition, downloaded
   together with the language, nothing to set up;
- "Windows OCR" — built into Windows 10 and 11, reads Chinese,
   Japanese and Korean better, as well as small and colored text
   in games.
The choice applies to translating an area, live translation and
translation on a screenshot.

Windows OCR needs the text recognition package for the language you
translate from: Windows Settings → Time & language → Language →
"Add a language" → choose the language → "Install". The "Optical
character recognition" option must be turned on.
If the package is missing, Tesseract recognizes the text and the
program shows a hint with the "Open language settings" button.

An icon in the title bar of the translation window shows how the text
was recognized (hover the mouse over it to see a hint).

## 13. Online translation: DeepL and Google

Translation via DeepL or Google with your own API key. It is usually
more accurate than offline translation, especially for long phrases.
It is off by default: the program translates offline.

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

If something goes wrong, the program translates offline as usual.
Icons in the title bar:
- the letter "D" or "G" in the title bar of the translation window
   means the service translated the text;
- a crossed-out letter — the key was not accepted or the character
   limit ran out; a hint appears with the "Switch to offline"
   and "Keys…" buttons, and the menu shows a red
   "key not accepted" mark next to the service;
- a crossed-out cloud — no internet or a service error.
To go back to offline translation: Menu → "Online translation" →
"Offline (built-in)".

## 14. Program menu

The menu opens when you right-click the "T" icon in the tray.
Selected items are marked with a check mark. The menu closes when you
click outside it or press Esc. Settings are saved automatically.

- "Interface language" — the language of the program menu and
   windows (17 languages). Changes immediately.

- "Translation language" — "From language", "To language", "Detect text language",
   "Remove language" (see section 5).

- "Translation hotkey" — which key calls area translation:\
   Tilde key \~, Alt + \~, Ctrl + \~ or "Custom key…".

- "Translation font size" — the text size in the translation window (8 to 24).

- "Translation window color" — ready-made color schemes for the translation window
   and the selection frame, your own schemes and "Customize colors…"
   (see section 15).
   In a cat theme the item is grey with the "(set by theme)" mark: the
   colors are set by the theme.

- "Themes" — "Standard", "Kitty (dark)", "Kitty (light)",
   "New Year Kitty (dark)", "New Year Kitty (light)", "No cat" and
   "Remove theme" (see section 16).

- "Screenshot" — "Take screenshot" and "Screenshot hotkey": PrtScr or
   a custom key (see section 9).

- "Live translation" — turn live translation on and off, its key
   (F9 or a custom one), check frequency and description
   (see section 10).

- "Chat reply translation" — "Reply hotkey" (F8 or a custom one),
   "About reply translation" (see section 11).

- "Text recognition" — Tesseract or Windows OCR (see section 12).

- "Online translation" — offline, DeepL or Google, keys
   (see section 13).

- "Start with Windows" — the program starts by itself when you sign in
   to Windows. If you move the program folder, the path is updated on
   the next start.

- "Toolmach Lingua update" — automatic update checks ("Once an hour",
   "Once a day", "Once a week" or "Once a month")
   and a manual check (see section 18).

- "Check files (internet required)" — checks the program files (see section 19).

- "About Toolmach Lingua" — version, author, license, components used,
   "User guide" (this guide) and the "Version history" link.

- "Support the project" — the page for supporting the author.

- "Exit" — close the program.

Custom key (for translation, screenshot, live translation and chat reply).
In the "Custom key" window simply press the key or combination
you want: up to two modifier keys (Ctrl, Alt, Shift, Win) and one
main key or mouse button (middle, side buttons).
The program tells you right away whether the combination fits.
These cannot be assigned:
- system combinations (Ctrl+C, Alt+Tab and similar), the left and
   right mouse buttons and Esc; letters, digits and Space need Ctrl,
   Alt or Win;
- a combination taken by another program;
- a combination already assigned to another Toolmach Lingua feature.\
"Assign" — save, "Reset to \~" — return the default
key, "Cancel" — keep the old one.

## 15. Colors and your own color schemes

Ready-made schemes: menu → "Translation window color" → choose a scheme
(for example, "White background, black text").

Your own schemes: menu → "Translation window color" → "Customize colors…".

In a cat theme the colors are set by the theme, and this item is
unavailable (see section 16). Your schemes are kept and come back when
you choose "Standard".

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

## 16. Themes and the Catish language

A theme changes the look of the program: the tray menu, the
translation window, the program windows and the tray icon.

How to choose a theme: menu → "Themes":
- "Standard" — the usual look of the program (blue window title
   bars).
- "Kitty (dark)" — dark windows with a ginger frame, grey cats.
- "Kitty (light)" — light windows with a pink frame, ginger cats.
- "New Year Kitty (dark)" — blue windows with a golden frame, grey
   cats.
- "New Year Kitty (light)" — light windows with red title bars, ginger
   cats.

Themes that are not downloaded yet are marked "download". Downloading
needs an internet connection; one theme is 14 to 21 MB. While it
downloads, a window with percentages is shown. Themes are stored in the
themes folder next to the program.

When new cats are added to a theme you have downloaded, the program
loads them by itself after it has been updated. You do not need to click
anything. If there is no internet connection, the old theme stays, and
the program tries again the next time it starts.

What changes in a cat theme:
- the tray menu — in the theme colors, paw prints run from "Exit" to
   the edge, "About Toolmach Lingua" has a kitty icon;
- the tray icon — a cat face (grey while paused);
- the translation window — with ears on the title bar, scratches, paw
   prints at the bottom, a picture in the lower right corner and a cat
   sitting on the window frame (a different one each time);
- the program windows (questions, downloads, "About Toolmach Lingua"
   and others) — in the theme colors, with ears, paw prints and a cat
   on the frame;
- the colors of the translation window are set by the theme, so
   "Translation window color" is unavailable.

What the New Year themes add:
- snow on the top edge of the windows and a red hat between the ears;
- a string of lights and snowflakes at the bottom of the translation
   window;
- New Year cats on the frame and New Year pictures in the corner.
You can turn on the New Year themes at any time of the year. They do not
turn on or off by themselves.

"No cat" — no cat sits on the window frames. The ears, paw prints,
corner picture and scratches stay, and in a New Year theme so do the
hat, the snow and the lights. The item works only in a cat theme. Hover
the mouse over it to see a hint.

"Remove theme" — remove a downloaded theme and free disk space. If you
remove the theme that is currently selected, the program returns to
"Standard". You can download the theme again at any time.

The Catish language:

The menu "Translation language" → "To language" has "Catish" (a white
flag with a dark paw). It works with any look:
- in the dark cat themes — grey kitties, in the light ones — ginger;
- in "Standard" — ginger kitties. If no cat theme is downloaded yet,
   "Catish" is marked "download": the program downloads a small set of
   kitties (about 3 MB, an internet connection is needed).
Translation into Catish:
- every word is replaced with a kitty; the same word always becomes
   the same kitty;
- punctuation marks and line breaks stay in place;
- the word "Pikabu" and links to Pikabu become a special Pikabu
   kitty;
- at the bottom of the window there is a random cat motto, a new one
   each time;
- "Translation font size" is unavailable meanwhile: the kitties have
   a fixed size;
- copying (Ctrl+C or right click) puts 🐱 in place of every word on
   the clipboard;
- after the download no internet is needed: the kitties are stored in
   the program;
- it works everywhere: area translation, translation on a screenshot
   and live translation.

Catish is of no use at all, only joy.

To go back to normal translation, choose another language in
"To language".
If you choose "Standard" while Catish is on, the program restores the
language that was chosen before Catish. You can turn Catish on again
in "To language"; the look does not change.

## 17. Pause

A double click with the left button on the tray icon pauses the
program: the translation, screenshot and live translation keys do
nothing (handy if a game needs these keys). Another double click
turns the program back on.
When you hover the mouse over the icon, the tooltip shows that the
program is paused.

## 18. Program updates

Menu → "Toolmach Lingua update":
- "Automatic update check (internet required)" — the program checks for a new version by
   itself "Once an hour", "Once a day",
   "Once a week" or "Once a month" (your choice).
   Off by default.
- "Check for updates (internet required)" — check right now.

If there is a new version, the program asks for permission, downloads
only the changed files, replaces them and restarts.
Downloaded languages and your settings are kept.
If something goes wrong, the previous version is restored.
Checking and downloading need internet. Nothing about you is sent.

What changed in the new version: the "What's new in this version?" link in the
window after the update, or "Version history" in the "About Toolmach Lingua"
window.

## 19. File check

Menu → "Check files (internet required)".
The program checks its files, translation models and language files
and downloads damaged or missing ones again. Use it if translation
suddenly stopped working or works with errors.
On every start the program also does a quick offline check and tells
you if something is wrong.

## 20. Where data is stored

Everything is in the program folder, next to Toolmach.exe:
- settings.json — your settings;
- toolmach.log — the work log (useful when reporting a bug);
- themes — downloaded themes and the kitties of the Catish language
   (see section 16);
- python, models, tessdata — the translation helper, translation
   models and text recognition files (downloaded automatically).
   The program has its own Python in its folder: it does not use or
   change the Python installed on your system;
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
The exception is online translation (see section 13):\
with it, the recognized text is sent to DeepL or Google.

## 21. Resetting the settings

1) Close the program: right-click the icon → "Exit".
2) Delete the settings.json file in the program folder.
3) Start the program again.

All settings return to their defaults; your own color schemes and
online translation keys are deleted. Downloaded languages stay.

## 22. Moving to another computer or a USB drive

Close the program and copy the whole Toolmach folder.
Settings and downloaded languages move with it, nothing has to be
downloaded again. Online translation keys must be entered again on
the new computer (see section 13). If "Start with Windows" was on, the
path is updated on the first start in the new place.

## 23. How to remove the program

1) If you turned on "Start with Windows", uncheck it in the menu.
2) Close the program: right-click the icon → "Exit".
3) Delete the Toolmach folder and the desktop shortcut (if you
   created it).

The program leaves nothing else on the computer.

## 24. If something does not work

Nothing happens when I press the translation, screenshot or live
translation key:
- is the program paused? (see section 17);
- are both languages chosen: "From language" and "To language"?
- another program may have taken the key — choose another one in
   the menu;
- is the program running? The "T" icon must be in the tray.

PrtScr opens the Windows Snipping Tool instead of the Toolmach Lingua
screenshot:\
restart Toolmach Lingua or assign another key to the screenshot
(section 9).

The message "No text found" appears:
- select a larger and more precise area;
- the text must be in the "From language" language; if you do not know
   the language, turn on "Detect text language";
- for Chinese, Japanese, Korean and small text, try Windows OCR
   (section 12).

The translation is strange or has errors:
- check that "From language" is set correctly;
- select whole sentences: the translation is more accurate;
- very small or stylized text is recognized worse; enlarge it if
   you can;
- try online translation via DeepL or Google (section 13).

Live translation does not update:
- the window with the text may be covered by another window — live
   translation is paused until the window is visible;
- check that "Pause" on the tab above the frame is not
   pressed.

Online translation does not work (a crossed-out letter or a
crossed-out cloud in the title bar of the translation window):\
see section 13.

The game shrinks to a window on the desktop when you translate:\
the game resolution is lower than your monitor's. In the game
settings, choose the same resolution as your monitor or borderless
window mode.

A black screen instead of the game:\
this happens with old games: the game runs in exclusive full-screen
mode, which the program cannot see. Switch the game to windowed or
borderless mode in its graphics settings. If the game has no such
mode, maximize the game window or use a tool like Borderless Gaming.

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

## 25. Author and license

- Author: Wizardsl
- Email: toolmachlingua@gmail.com
- Website: https://toolmach.click

Found a bug or have an idea? Write an email and, if possible, attach
the toolmach.log file and a screenshot.

License: Toolmach Lingua — Freeware License (free program).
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

[![VirusTotal](https://img.shields.io/badge/VirusTotal-report-394EFF?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/4b3fb142fe8dd79303f7344528d988f256d76b95daad2c8ff3dbbec8223416bd)

In this version only one antivirus, Bkav Pro, reports the archive. We believe this is a false positive and have written to Bkav.

File: `Toolmach_0.23.4_portable.zip`  
SHA-256: `4b3fb142fe8dd79303f7344528d988f256d76b95daad2c8ff3dbbec8223416bd`

Check the hash in PowerShell:

```powershell
Get-FileHash .\Toolmach_0.23.4_portable.zip -Algorithm SHA256
```
