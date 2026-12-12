# Lab Tools

Software for the lab's 512-channel recording and stimulation setup: watch, record, stimulate and view the chip.

**Download page: https://hw116-byte.github.io/LabTool/**

## Download

| | | |
|---|---|---|
| **Mac** | [**Download for Mac**](https://github.com/hw116-byte/LabTool/releases/latest/download/LabTools-mac.zip) | 134 MB · Apple silicon (Intel works, needs internet to install) |
| **Windows** | [**Download for Windows**](https://github.com/hw116-byte/LabTool/releases/latest/download/LabTools-windows.zip) | 108 MB · Windows 10/11, 64-bit |

V0.12.12.26 · 12 Dec 2026. New: recordings can be saved as NWB files. File type on the Record tab picks the Lab Tools .dat, NWB (about 40 % of the size, the lab's layout; each file is checked against the recording byte for byte) or both; `./labtools recordings nwb` converts an existing recording. Also in the Mac app: `labtools`, a command line for people and AI agents (`./labtools` in the Lab Tools folder; guide in `AGENTS.md`). The live view from the FPGA board reaches the screen in about 8 ms, with nothing lost. Also in the Mac app: stimulation and spike finding through the FPGA board (XEM8305, USB 3), support for the board's 1 GiB DDR4 stream buffer, Find a setting (Cmd+F), Spectrum view, Spikes only recording, and the SpikeGadgets 128 headstage. The Windows download is the same program as in V1. Checksums and earlier builds are on the [Releases page](https://github.com/hw116-byte/LabTool/releases).

## Install on a Mac

1. Download `LabTools-mac.zip`. It goes to your Downloads folder.
2. Open **Terminal**, paste this line and press Return:

```bash
cd ~/Downloads && if [ -f LabTools-mac.zip ]; then ditto -x -k LabTools-mac.zip ~; else ditto "Lab Tools" ~/"Lab Tools"; fi && sh ~/"Lab Tools/Install Lab Tools.command"
```

This puts the app in `~/Lab Tools`, checks that it works and opens it. On an Apple silicon Mac it takes under a minute and needs no internet, because Python comes with the download. No password is needed. The app is not signed by Apple, so double-clicking the installer is blocked; the Terminal line avoids that.

After that, open `~/Lab Tools/softwares/Lab Tools.app`. Keep it inside the `Lab Tools` folder.

## Install on Windows

1. Download `LabTools-windows.zip`, right-click it and choose **Extract All**.
2. Open `Lab Tools\softwares\stream_plotter.exe`. Nothing needs to be installed. If Windows warns about an unknown app, choose **More info → Run anyway**.
3. For recording from the headstage, install the [FTDI D2XX USB driver](https://ftdichip.com/drivers/d2xx-drivers/) once.

Keep the subfolders of `Lab Tools` together. The folder can be moved or renamed.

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
