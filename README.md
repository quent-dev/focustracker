# Focus tracker

Small personal native UI app in Blood. Blood is pre-alpha, so keep this out of production use. It is a local learning app for trying the daily habit checklist on your own machine.

The window shows today's habit list. One click marks a habit done. Checks stay if you close and reopen the app on the same day. Settings lets you choose how many tasks to track and rename each one. Week and Month show GitHub-style blocks for each habit, filled in on days it was done.

Savings holds the Sarelly Cash Savings project. Set a dollar goal and how many months it covers; the app turns that into daily, weekly, and monthly targets. After the goal is set, the form collapses until you click Revise goal. Each day you can add how much you saved and what you did. The pane shows daily, weekly, monthly, and total progress as an amount against the target and as a percentage.

Timer is a Pomodoro countdown. Choose 15, 25, 45, or 60 minutes, or type another length from 1 to 180. Name what you want to spend the time on, then start. Pause, resume, or reset while it runs. Each finished block keeps the local day it ended on. Today's list shows only today's blocks, and earlier blocks from this week sit below it. If Focus stays open past midnight, the day rolls forward on the next check.

## Windows local testing

Windows 10/11 x86-64 UI is experimental. Native windows use Win32, Direct3D 12, and DirectWrite.

### Install Blood

Release v0.0.26 includes `blood-0.0.26-windows-x86_64.zip`. The official installer is:

`https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.ps1`

Download and inspect that script, then in PowerShell run `powershell -File install.ps1` or `pwsh -File install.ps1`. It installs to `%LOCALAPPDATA%\Programs\Blood\bin`. Open a new terminal and run `blood --version`.

Native builds need Clang 16+, `lld-link`, Visual Studio Build Tools with the C++ desktop workload, and a Windows 10/11 SDK. See [windows-bootstrap.md](https://github.com/anomalyco/blood/blob/v0.0.26/docs/windows-bootstrap.md) and the [raw copy](https://raw.githubusercontent.com/anomalyco/blood/v0.0.26/docs/windows-bootstrap.md).

### Run on Windows

In PowerShell, from the folder that contains `package.blood`:

```powershell
blood test
blood run
```

Optionally build a native binary, then start it:

```powershell
blood build focus.main -o focus.exe
.\focus.exe
```

The window title is **Focus**. Click a habit to mark it done or clear it. Use **Settings** to change the task count (1 to 12) and names. Use **Today**, **Week**, **Month**, **Savings**, and **Timer** to switch views.

### Saved state on Windows

Checks, task names, history, Sarelly Cash Savings, and finished Pomodoro blocks are stored in:

`%LOCALAPPDATA%\focus-tracker\today.json`

If `LOCALAPPDATA` is unset, the app uses `%USERPROFILE%\AppData\Local\focus-tracker\today.json`. Set `FOCUS_TRACKER_STATE` to use a different file. The file records the local calendar day. Opening the app on a later day, or leaving it open past midnight, starts that day's list unchecked and keeps earlier days for the Week and Month views. Savings steps and the goal stay with the project. Finished focus blocks keep the local day they ended on.

## Linux

Blood is pre-alpha here too. You need `blood --version` and a desktop session that can open a window.

On Linux, native windows also need Clang 19 or newer, a Vulkan driver, `wgpu-native` v29, and the development packages for Wayland, XCB, xkbcommon, FreeType, HarfBuzz, and Fontconfig.

From the folder that contains `package.blood`:

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood test
blood run
```

If the linker cannot find wgpu-native, point Blood at the wrapper in this folder:

```sh
export BLOOD_CC="$PWD/wgpu-clang"
blood run
```

On some Linux VMs the default `clang` is older than 19, and `wgpu-clang` looks for `clang-19`. Set `BLOOD_CLANG` if that compiler lives under another name.

### Saved state on Linux

Checks, task names, history, Sarelly Cash Savings, and finished Pomodoro blocks are stored in:

`$XDG_DATA_HOME/focus-tracker/today.json`

or, if `XDG_DATA_HOME` is unset:

`$HOME/.local/share/focus-tracker/today.json`

Set `FOCUS_TRACKER_STATE` to use a different file.

## Default habits

- Drink water
- Move for 20 minutes
- One focus block
- Read 10 pages
- Plan tomorrow
