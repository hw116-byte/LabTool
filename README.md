# Lab Tools

Software for the lab's 512-channel recording and stimulation setup: watch, record, stimulate and view the chip.

**Download page: https://hw116-byte.github.io/LabTool/**

## Download

| | | |
|---|---|---|
| **Mac** | [**Download for Mac**](https://github.com/hw116-byte/LabTool/releases/latest/download/LabTools-mac.zip) | 134 MB · Apple silicon (Intel works, needs internet to install) |
| **Windows** | [**Download for Windows**](https://github.com/hw116-byte/LabTool/releases/latest/download/LabTools-windows.zip) | 108 MB · Windows 11 or Windows 10 (1809 or later), x64 |

**[Windows V0.12.15.26](https://hw116-byte.github.io/LabTool/#windows) · 15 Dec 2026.** The six Windows tabs now share a light layout, with more room for traces and a Guide in the top bar. Live uses cyan traces on a dark background. Open Display options on Live or View to adjust filters and scale. Open a .dat recording in View to compare 16 channels on one ADC, inspect a single channel or see raw counts. Batch can reuse the pattern already in the chip. Windows saves .dat files.

**Mac V0.12.12.26 · 12 Dec 2026.** The Mac ZIP is unchanged. It includes .dat and NWB recording, FPGA tools, the SpikeGadgets 128 headstage, Spectrum view, spike detection and the labtools command line. See AGENTS.md in the Mac download for the command guide.

[Releases and checksums](https://github.com/hw116-byte/LabTool/releases)

## Install on a Mac

1. Download `LabTools-mac.zip`. It goes to your Downloads folder.
2. Open **Terminal**, paste this line and press Return:

```bash
cd ~/Downloads && if [ -f LabTools-mac.zip ]; then ditto -x -k LabTools-mac.zip ~; else ditto "Lab Tools" ~/"Lab Tools"; fi && sh ~/"Lab Tools/Install Lab Tools.command"
```

This puts the app in `~/Lab Tools`, checks that it works and opens it. On an Apple silicon Mac it takes under a minute and needs no internet, because Python comes with the download. No password is needed. The app is not signed by Apple, so double-clicking the installer is blocked; the Terminal line avoids that.

After that, open `~/Lab Tools/softwares/Lab Tools.app`. Keep it inside the `Lab Tools` folder.

## Install on Windows

1. Download [LabTools-windows.zip](https://github.com/hw116-byte/LabTool/releases/latest/download/LabTools-windows.zip). Right-click it and choose **Extract All** into a new, writable folder.
2. Keep the subfolders together and open `Lab Tools\softwares\stream_plotter.exe`. Python is included.
3. For a first check with hardware disconnected, open **Live** and change **Source** from **Board** to **Simulator (no hardware)** before pressing **Start**. Press **Stop** when finished.

The simulator applies only to Live. For real hardware access, install the [FTDI D2XX USB driver](https://ftdichip.com/drivers/d2xx-drivers/). The app is unsigned. Check the ZIP against [SHA256SUMS.txt](https://github.com/hw116-byte/LabTool/releases/latest/download/SHA256SUMS.txt) and follow your lab’s software policy.

## What is in each download

| | Mac | Windows |
|---|---|---|
| Program | Lab Tools app: Live, Record, Stimulate, View and Sound timing tabs, FPGA tools, built-in simulator | `stream_plotter.exe`: Chip Control, SPI Config, Record, Batch, Live and View tabs |
| Hardware | SpikeGadgets headstage through the MCU; FPGA board (Opal Kelly XEM8305) over USB 3 | Headstage over FTDI USB |
| Comes with | Python 3.12 and every package; Opal Kelly FrontPanel runtime for the XEM8305; channel map built in | Helper programs, simulator, channel-map workbooks |
| Not included | FPGA design files (the board loads its design from its own flash), recordings, stimulation patterns | Recordings, stimulation patterns |

Each download has a `README.txt` with the details. The Mac step-by-step checklist is `support/stream_plotter_mac/SOP.txt`.

**Stimulation from the Mac is not verified for animal use.** Run the bench checklist with hardware and no animal first.

## Third-party software

The Mac download includes Python 3.12 (python-build-standalone) and the packages listed in `support/stream_plotter_mac/release/requirements.txt`, each under its own licence. It also includes libusb (LGPL 2.1) and Opal Kelly's FrontPanel 6.1.0 Python module. The FrontPanel module is integrated for use with Opal Kelly devices only, and Opal Kelly's licence sits next to it (`support/python/lib/python3.12/site-packages/ok/OPAL_KELLY_LICENSE.txt`).
