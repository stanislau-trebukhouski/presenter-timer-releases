# Presenter Timer

A meeting timer and agenda that stays out of the screen you share.

![Three views of the timer: a large countdown, the plan with every part of the meeting, and the plan in the light theme](docs/screenshots.png)

I made this for my own calls, where I show things to the team and need to keep to a plan. A timer in a browser tab is something everyone on the call can see. This one floats above your other windows and shows the part you're on, the time left, what comes next and your own note.

**[Download version 0.1.0](https://github.com/stanislau-trebukhouski/presenter-timer-releases/releases)** for Windows, macOS or Linux. It's an early build.

## What it does

- **Re-plans the meeting as you go.** Finish a part early and the minutes you saved go to the next one. Add a minute and the later parts get shorter, starting from the last.
- **Warns you in time.** The countdown turns amber in the last fifth of each part and red just before the end.
- **Works while another app is in front.** Hold Ctrl+Shift (Cmd+Shift on a Mac) and press → for the next part, ↑ for one more minute, or Space to pause.
- **Lets you undo.** One press takes back the last step.
- **Imports an agenda** from a CSV or TXT file.
- **Keeps everything on your computer.** There is no account, and nothing is sent anywhere.

## Will people see it when I share my screen?

| System | Hidden from screen share |
|---|---|
| Windows 10 (2004 or later), Windows 11 | Built to be hidden |
| macOS | Built to be hidden. Zoom may need a setting changed |
| Linux | No, people will see it |

I'm still testing this on real calls, so try it once before an important meeting.

## Installing

The builds aren't signed yet, so your system will warn you.

- **Windows:** run the `.exe`, or unpack the `.zip` if you'd rather not install. If you see "Windows protected your PC", choose "More info", then "Run anyway".
- **macOS:** open the `.dmg`. macOS may block the first launch; you can allow the app in System Settings, under Privacy & Security.
- **Linux:** make the `.AppImage` executable, then run it.

This repository holds the installers. The source code is private.
