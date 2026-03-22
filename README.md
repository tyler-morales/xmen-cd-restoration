# 🕹️ X-Men Burger King CD-ROM Restoration (2001)

A digital preservation project dedicated to reviving the "lost" promotional X-Men games released by Burger King in 2001. This repository contains the raw binary evidence and the corrected ISO images required to run these games on modern hardware.

---

## 🛠️ The Technical Challenge
These discs were authored using a non-standard **MODE1/2352** raw sector format. Most modern OSs try to read them as 2048-byte data tracks, leading to "Disk Not Readable" errors or corrupted files.

**The Fix:** We performed a bit-for-bit acquisition using `dd` to capture the raw 2352-byte blocks (including sync and error correction data), then utilized `bchunk` to strip the "sector rind," resulting in clean, playable 2048-byte ISOs.

---

## 🚀 Installation Guide (macOS + UTM)

To play these games today, you need a virtualized Windows XP environment. Follow these steps to get the "Time Capsule" running.

### 1. Prerequisites
* **UTM for Mac:** [Download here](https://mac.getutm.app/)
* **Windows XP ISO:** Located in `./tools/vm-setup/`
* **X-Men ISOs:** Located in `./iso-outputs/`

### 2. Setting up the VM
1. Open **UTM** and click the **+** to create a new VM.
2. Select **Virtualize** > **Windows**.
3. When prompted for an ISO, select the `en_windows_xp_...iso` from the `tools` folder.
4. Allocate **512MB RAM** and **10GB Drive Space** (XP is lightweight!).

### 3. Importing the X-Men Discs
Once Windows XP is installed:
1. **Shut down** the VM.
2. Go to the **VM Settings** > **Drives**.
3. Click **New Drive** > **CD/DVD Image**.
4. Click **Import** and select an ISO from `./iso-outputs/` (e.g., `magneto_fixed01.iso`).
5. **Repeat** for Nightcrawler and Wolverine.

### 4. Running the Games
1. Start the VM.
2. Go to **My Computer** > **D: Drive**.
3. Run `setup.exe`. 
   * *Note: If prompted, install the included QuickTime 5. These games rely on it for cinematic playback.*
4. **Pro-Tip:** Copy the game `.exe` to the `Startup` folder in Windows XP for a true "arcade boot" experience.

---

## 📂 Repository Structure
* `archive/raw-dumps/`: The original 2352-byte `.bin` and `.cue` files (The "Source of Truth").
* `iso-outputs/`: The sector-stripped, ready-to-play ISOs.
* `tools/vm-setup/`: Essential drivers and the Windows XP installer.

---

## ⚖️ Legal & Preservation
These games are considered **Abandonware**. This project exists solely for digital preservation and educational purposes. No commercial use is intended.

**Built in Pilsen, Chicago.** 🧙
