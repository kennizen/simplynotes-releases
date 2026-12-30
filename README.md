# Simply Notes

Sticky notes that wait at the edge of your screen, for Mac and Windows. Move the mouse there to see them, click one to
write, and they slide away again. On an Android phone they are on a board. If you want, your notes are the same on all your devices.

![The control center of Simply Notes, with colorful paper notes on a board](images/control-center.webp)

This is the place to download the app. The source code isn't here.

## Download

| Your device | File |
|---|---|
| Mac with macOS 11 or later, with an Apple or an Intel chip | [Simply-Notes-Mac.dmg](https://github.com/kennizen/simplynotes-releases/releases/latest/download/Simply-Notes-Mac.dmg) |
| Windows 11 | [Simply-Notes-Windows.exe](https://github.com/kennizen/simplynotes-releases/releases/latest/download/Simply-Notes-Windows.exe) |
| Phone with Android 7 or later | [Simply-Notes-Android.apk](https://github.com/kennizen/simplynotes-releases/releases/latest/download/Simply-Notes-Android.apk) |

Older versions are under [Releases](https://github.com/kennizen/simplynotes-releases/releases).

**Your device will warn you the first time.** Simply Notes is a hobby project. It isn't signed with a paid developer certificate, and isn't in the Play Store. The steps below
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
- **The Mac says that the app isn't supported.** Then its macOS is older than version 11. You can see the version under **About
  This Mac** in the Apple menu.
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

## Install on Android

1. Open this page on your phone, and download the file.
2. Open it from your downloads. Android says that your browser may not install apps from there. Go to the **Settings** that it
   offers, and allow it.
3. Go back, and tap **Install**. If Play Protect warns that it doesn't know the app, look for the choice to install it anyway.

**Good to know**

- **You can turn that setting off again** afterwards. The app keeps working.
- **It says that the app isn't installed.** Then there may be a Simply Notes on the phone from somewhere else than this page. Removing that also deletes
  its notes, so export them first, or sync them.

## First steps

On a computer:

- **Add a note:** move the mouse to the middle of the right edge of the screen and click the plus button, or press the
  shortcut from any app.
- **See your notes:** move the mouse to that edge. The notes stretch out as you go over them.
- **Open a note:** click it. Everything you type is saved right away.
- **See all notes:** open the control center from the menu bar on a Mac, or from the system tray on Windows. Search,
  folders, settings and all the shortcuts are there.

On a phone, tap **New note** at the bottom right to write one, and tap any note on the board to open it.

| | Mac | Windows |
|---|---|---|
| New note, from any app | Control + Option + Command + N | Ctrl + Win + Alt + N |
| Go through the notes | Control + Option + Command + up or down | Ctrl + Win + Alt + up or down |
| Tick off an item | Command + Return | Ctrl + Enter |
| Close a note | Esc | Esc |

**If something looks odd on a computer, it may be meant that way**

- The notes slide away after 3 seconds. Move the mouse to the edge to bring them back, or turn this off in the settings.
- They don't show over full-screen apps, unless you turn that on in the settings.
- They are only on your main screen.
- Closing the control center doesn't quit the app. Do that from its icon in the menu bar or the system tray.

## Sync your devices

You don't need an account. If you want the same notes on all your devices, make one in the settings, under **Sync**, and sign in on each device.

- **Keep the recovery key.** The app shows it once, after you made the account. If you forget your password, only this key gets you back in.
- **Nobody else can read your notes.** They are encrypted on your device before they are sent. So we can't help if you lose both the password and the recovery key.
- **An account has room for** 100 notes, 10 folders and 1 MB. Everything else stays on your device and keeps working. The limits keep this free for everyone.
- **What you write is sent** about half a second after you stop typing. Other devices fetch it when the app starts, and then once an hour.
- **Only one new account an hour** can be made from one network.

## Update

Quit Simply Notes, download the newest version and install it over the old one. Your notes stay. The app doesn't
look for updates by itself, and your device may show the same warning again.

## Remove

- **Mac:** quit the app and move it from Applications to the trash.
- **Windows:** remove it under **Settings**, **Apps**. If the uninstaller offers to delete the app's data, that means your notes.
- **Android:** remove it like any other app. This deletes the notes on the phone too.

On a computer, your notes stay in this folder after that:

| | |
|---|---|
| Mac | `~/Library/Application Support/com.prachurjya.simply-notes` |
| Windows | `%APPDATA%\com.prachurjya.simply-notes` |

Delete it if you want to remove them too. You can't get them back after that.

## Your notes

Without an account they are only on your own device, and the app sends nothing anywhere. With one, our server has an encrypted copy, which
we can't read. Syncing isn't a backup: what you delete on one device goes from the others too. To keep a copy, use the export button at
the top of the control center. More is on the [privacy page](https://simplynotes.prachurjya.in/privacy).

## Something wrong?

Tell about it under [Issues](https://github.com/kennizen/simplynotes-releases/issues). Say which version you have, and
whether you use a Mac, Windows or Android. Issues are public, so don't put private notes in a screenshot.
