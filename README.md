<p align="center">
  <img src="docs/icon.png" width="128" alt="rufusForMac icon">
</p>

<h1 align="center">rufusForMac</h1>

<p align="center">
  <b>Simple Rufus for Mac. Flash Windows, macOS, and Linux USB drives.</b><br>
  Built-in NTFS, a downloader for official installers, and the real Rufus options when you want them.
</p>

<p align="center">
  <a href="https://github.com/Hashim1999164/rufusForMac/releases/latest"><b>⬇︎ Download for Mac</b></a>
  &nbsp;·&nbsp; macOS 13 or newer &nbsp;·&nbsp; Apple silicon and Intel
</p>

---

## What is it?

rufusForMac is a simple Rufus style app for Mac. It makes a bootable USB stick for:

- 🪟 **Windows 10 / 11** installer for a PC
- 🍎 **macOS** installer for a Mac
- 🐧 **Linux** (Ubuntu, Mint, Fedora, Debian and more), to try or install

It stays simple: pick a system, pick the USB drive, click Create USB. The right settings are chosen for you.

- **Built-in NTFS.** Formats and writes NTFS directly, with no macFUSE. Windows images with a large `install.wim` can use NTFS + UEFI:NTFS, like Rufus.
- **Built-in downloader.** Download macOS, Windows, and Linux installers from Apple, Microsoft, and the Linux projects, then flash them.
- **Flash Windows, Mac, and Linux.** Write bootable USB drives for all three from the same app.
- **Real Rufus properties.** Switch to Advanced for partition scheme, target system, file system, cluster size, Windows User Experience options, persistence, bad blocks, and the rest of the Rufus drive and format controls.

## Install

1. [Download the latest version](https://github.com/Hashim1999164/rufusForMac/releases/latest). Use the file ending in `.dmg`.
2. Open it and drag **rufusForMac** into your **Applications** folder.
3. Open rufusForMac from Applications.
   If your Mac says it can't be opened, go to **System Settings › Privacy & Security**, scroll down and click
   **Open Anyway**. (This happens because the app isn't registered with Apple. It's safe and open source.)

Already use [Homebrew](https://brew.sh)? Run `brew install --cask hashim1999164/tap/rufusadvanced` instead.

## How to use it

1. **Plug in a USB stick.** ⚠️ Everything on it will be erased. Copy your files off first.
2. **Choose what to put on it:** drag a file (`.iso`, `.dmg`, macOS installer…) onto the window,
   or click **macOS**, **Windows** or **Linux** to download it.
3. **Pick your USB drive and click Create USB**, confirm, and type your Mac password.
   Wait until it says **Your USB drive is ready**.

That's it. The right settings are chosen automatically. Want every Rufus option? Switch to **Advanced** at the
top of the window.

### Making a macOS installer

Click **macOS**, then **Get Installer** next to the version you want.
The app downloads it from Apple, installs it into Applications, checks it, and selects it for you. Then click **Create USB**.

### Making a Windows installer

Click **Windows**, choose the version and your language, click **Get download links**, then **Download & Use**.
When it's done, pick your USB drive and click **Create USB**. The options to skip the TPM / Secure Boot check and the
Microsoft account sign-in are already turned on.

## Questions

**What size USB stick do I need?**
16 GB or more for Windows and macOS. 8 GB is usually enough for Linux.

**Does it support NTFS?**
Yes. NTFS is built in. You do not need macFUSE.

**Can it download the operating system for me?**
Yes. The Download Center fetches macOS, Windows, and Linux from the official sources.

**Why does it ask for my password?**
macOS only lets you write to a USB stick after you confirm with your password.

**Can it erase the wrong disk?**
No. Your Mac's own disks are never shown. Only USB sticks and SD cards.

**How do I start a computer from the USB stick?**
On a PC: plug it in, turn the PC on and press the boot menu key (often **F12**, **F11**, **F8** or **Esc**), then pick
the USB stick. On a Mac (macOS installer): hold the **power button** (Apple silicon) or **Option ⌥** (Intel) while it
starts, then pick the installer.

**macOS installer: "The bless of the installer disk failed"?**
macOS is protecting the USB drive. Open **System Settings › Privacy & Security › Full Disk Access**, turn on
rufusForMac, reopen it and try again.

**Something went wrong?**
Click **Log** at the bottom of the window, copy it, and
[open an issue](https://github.com/Hashim1999164/rufusForMac/issues). We'll help.

**Is it free?**
Yes. Free and open source.

---

<sub>
More details: every feature and option, the command line tool, building from source: <a href="docs/DETAILS.md">docs/DETAILS.md</a>.
Want to help? See <a href="CONTRIBUTING.md">CONTRIBUTING.md</a>.<br>
rufusForMac is an independent project inspired by and partly based on <a href="https://rufus.ie">Rufus</a> by Pete Batard
(not affiliated). Credits: <a href="docs/DETAILS.md#credits">docs/DETAILS.md</a>. License: <a href="LICENSE">GPLv3</a>.
</sub>
