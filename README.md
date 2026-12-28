# Traffic Beyond Range

See aircraft beyond the EuroScope range.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest) · [Manual in PDF](manual/Traffic-Beyond-Range-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Traffic-Beyond-Range/total?label=downloads)

![Traffic Beyond Range](images/traffic-beyond-range.png)

## Install and use, in short

1. Download [`Traffic-Beyond-Range-Quick.exe`](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest/download/Traffic-Beyond-Range-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFRTRF 315` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

**Traffic Beyond Range** draws the aircraft outside the range of your connection, using the public data of the network.

### What it is for

- See the traffic that comes from far away.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Traffic-Beyond-Range-Quick.exe`](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest/download/Traffic-Beyond-Range-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Traffic-Beyond-Range-Setup.exe`](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest/download/Traffic-Beyond-Range-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Traffic-Beyond-Range.zip`](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest/download/Traffic-Beyond-Range.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Traffic-Beyond-Range.dll`](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest/download/Traffic-Beyond-Range.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Traffic-Beyond-Range-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Traffic Beyond Range** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Traffic-Beyond-Range-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Traffic-Beyond-Range-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Traffic-Beyond-Range.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Traffic-Beyond-Range.dll**.
3. Click **Traffic Beyond Range** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Traffic-Beyond-Range-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Traffic-Beyond-Range-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Traffic Beyond Range**, press **Unload** and delete the file. EuroScope goes back to what it was.

## The window

### The radar with the aircraft beyond range

![The radar with the aircraft beyond range](images/traffic-beyond-range-numbered.png)

| No. | What it is |
|---|---|
| **1** | Aircraft beyond range: like the others, but only to look at. |

## Step by step

### Choosing the levels

1. `.LFRTRF 315` shows up to FL315.
2. `.LFRTRF 100 315` shows only between FL100 and FL315.
3. `.LFRTRF 0` shows none.

### Looking at an aircraft

1. Rest the mouse on it: the box with the data appears.
2. Click the aircraft type to see the route with the times. Click again to remove it.

> [!NOTE]
> These aircraft come from the internet and are some seconds late. Do not use them to separate traffic.

## Commands

| Command | What it does |
|---|---|
| `.LFRTRF 315` | Highest level shown; 0 switches it off. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Traffic-Beyond-Range/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Traffic-Beyond-Range
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
