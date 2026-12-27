# Simply Notes

Sticky notes that wait at the edge of your screen, for Mac and Windows. Move the mouse there to see them, click one to
write, and they slide away again.

![The control center of Simply Notes, with colorful paper notes on a board](images/control-center.webp)

This is the place to download the app. The source code isn't here.

## Download

| Your computer | File |
|---|---|
| Mac with an Apple chip (M1 or later), macOS 11 or later | [Simply-Notes-Mac.dmg](https://github.com/kennizen/simplynotes-releases/releases/latest/download/Simply-Notes-Mac.dmg) |
| Windows 11 | [Simply-Notes-Windows.exe](https://github.com/kennizen/simplynotes-releases/releases/latest/download/Simply-Notes-Windows.exe) |

Older versions are under [Releases](https://github.com/kennizen/simplynotes-releases/releases).

**Your computer will warn you the first time.** Simply Notes is a hobby project and isn't signed with a paid developer certificate. The steps below
show how to open it anyway. Only continue if you downloaded the file from this page.

## Install on a Mac

1. Open the downloaded file, and drag **Simply Notes** to **Applications**.
2. Open Simply Notes from your Applications. The Mac says that it can't check the app. Close that message, and don't
   move the app to the trash.
3. Go to **System Settings**, then **Privacy & Security**. Scroll down and click **Open Anyway** next to Simply Notes.
4. Confirm it, with your password if the Mac asks. From now on the app opens normally.

**Good to know**

- **There is no "Open Anyway" button.** It only shows for about an hour after you tried to open the app. Do step 2 again.
- **On macOS 14 or older** there is a shorter way: right-click the app, choose **Open**, and confirm.
- **The Mac says that the app isn't supported.** Then it probably has an Intel chip, and there is no version for that yet. You
  can see which chip it has under **About This Mac** in the Apple menu.
- **Don't run it from the window of the downloaded file.** Drag it to Applications first, or "Open at login" won't work.
- **A Mac from work or school** may not allow this at all. Only the people who manage it can change that.

## Install on Windows

1. Open the downloaded file. If your browser holds it back because few people have downloaded it, choose to keep it.
2. If Windows says that it protected your PC, click **More info**, then **Run anyway**.
3. Follow the installer.

**Good to know**

- **There is no "Run anyway".** Then **Smart App Control** may be on, which blocks every app that isn't signed. We don't
  recommend turning it off just for this app: it protects the whole computer, and may not be easy to turn on again.
- **You can't find the icon.** Windows puts new icons in the system tray behind the small arrow next to the clock. Drag it
  out to keep it in sight.
- **Windows on ARM** can run it too.
- **Windows 10** isn't tested. It may work.

## First steps

- **Add a note:** move the mouse to the middle of the right edge of the screen and click the plus button, or press the
  shortcut from any app.
- **See your notes:** move the mouse to that edge. The notes stretch out as you go over them.
- **Open a note:** click it. Everything you type is saved right away.
- **See all notes:** open the control center from the menu bar on a Mac, or from the system tray on Windows. Search,
  folders, settings and all the shortcuts are there.

| | Mac | Windows |
|---|---|---|
| New note, from any app | Control + Option + Command + N | Ctrl + Win + Alt + N |
| Go through the notes | Control + Option + Command + up or down | Ctrl + Win + Alt + up or down |
| Tick off an item | Command + Return | Ctrl + Enter |
| Close a note | Esc | Esc |

**If something looks odd, it may be meant that way**

- The notes slide away after 3 seconds. Move the mouse to the edge to bring them back, or turn this off in the settings.
- They don't show over full-screen apps, unless you turn that on in the settings.
- They are only on your main screen.
- Closing the control center doesn't quit the app. Do that from its icon in the menu bar or the system tray.

## Update

Quit Simply Notes, download the newest version and install it over the old one. Your notes stay. The app doesn't
look for updates by itself, and your computer may show the same warning again.

## Remove

- **Mac:** quit the app and move it from Applications to the trash.
- **Windows:** remove it under **Settings**, **Apps**. If the uninstaller offers to delete the app's data, that means your notes.

Otherwise your notes stay on the computer, in this folder:

| | |
|---|---|
| Mac | `~/Library/Application Support/com.prachurjya.simply-notes` |
| Windows | `%APPDATA%\com.prachurjya.simply-notes` |

Delete it if you want to remove them too. You can't get them back after that.

## Your notes

They are only on your own computer. There is no account, and the app sends nothing anywhere. Nothing is backed up
for you either. To keep a copy, use the export button at the top of the control center.

## Something wrong?

Tell about it under [Issues](https://github.com/kennizen/simplynotes-releases/issues). Say which version you have, and
whether you use a Mac or Windows. Issues are public, so don't put private notes in a screenshot.
