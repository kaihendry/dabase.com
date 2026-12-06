---
title: "Reverse engineering a MicroLite USB temperature logger"
date: 2026-12-06T13:38:00Z
description: "How Claude and I reverse engineered a Windows-only Fourier MicroLite logger's serial protocol and wrote a Linux CLI to download and control it."
tags: [ai]
---

I found an old [Fourier MicroLite](https://www.fouriersystems.com/products/usb_logger/data_logger.php)
USB temperature logger in a drawer. It only works with Windows software, and I
run Arch Linux, so I asked [Claude Code](https://claude.com/claude-code) to
reverse engineer it and dump the readings to CSV.

![Steps: plugging into Linux gets no replies; reading the vendor's .NET DLL reveals the EB 92 command format; Wine and a real Windows 10 VM also get no replies; unplugging and replugging makes it answer, so usbmon captures a real download; decoding the packets rescues 2,556 readings from 2014; result is a Linux CLI](/blog/2026/microlite-reverse-engineering.svg)
*[Excalidraw source](/blog/2026/microlite-reverse-engineering.excalidraw): open it at [excalidraw.com](https://excalidraw.com/)*

## 1. Silence

Inside the logger is a Silicon Labs CP2102 USB serial chip, so it shows up as
`/dev/ttyUSB0`. That's the easy part. Nothing we sent got a single byte back.

## 2. Read the vendor software instead

Claude unpacked the MicroLab Lite InstallShield installer, then the newer
DataSuite MSI. DataSuite is .NET, so instead of a full decompiler it parsed the
IL of `MicroLabAPI.dll` with [dnfile](https://github.com/malwarefrank/dnfile).
That gave us almost the whole protocol:

* 38400 baud 8N1, DTR on, RTS off
* commands are `EB 92 <op> <sum>`: `F0` status, `55` download, `AA` run,
  `44` stop, `0F` setup
* if it doesn't answer, send `EB 92 56 D3` at **600 baud** to wake it

## 3 & 4. Still silence, even on Windows

Running MicroLab Lite under Wine, with
[usbmon](https://docs.kernel.org/usb/usbmon.html) capturing the USB traffic,
showed the vendor app sending exactly those bytes, and still no reply. So Claude
installed Windows 10 in QEMU, passed the logger through, and drove the GUI
itself. "MicroLite was not found." It looked like a hardware fault.

## 5. Turn it off and on again

Then I unplugged it and plugged it back in, and it was detected. **The logger
only listens for a short while after it is plugged in.** Resetting the USB port
from software doesn't count; it needs a real power-on. With usbmon running we
captured a real download, and Linux could talk to it too.

## 6. Decode

The download is a 67-byte status block, then 245-byte packets
(`E5 04 6B <seq>`, 240 bytes of data, checksum). The data is 12-byte records: a
bit-packed timestamp (`YYYYYYMM MMDDDDDH HHHHmmmm mmSSSSSS`) followed by four
big-endian ADC samples. The thermistor table that turns ADC values into °C came
out of the DLL as well.

## 7. Data rescued

The logger held 2,556 readings from October 2014, when I was living in
Singapore: a steady 28 °C indoors, warmest around 2pm. The vendor software
refused the whole lot ("Download was aborted because of corrupted data")
because the old battery died mid-write and corrupted the last few records. The
CLI keeps everything up to that point.

## 8. A Linux CLI

[microlite-temperature-logger](https://github.com/kaihendry/microlite-temperature-logger)
is a single Python file with no dependencies, MIT licensed:

```bash
./microlite.py --wait download -o temps.csv --raw temps.bin
./microlite.py --wait setup --interval 60 --cyclic --comment "Office" --start now --yes
./microlite.py stop
```

`--wait` waits for you to plug the logger in, so it catches the short window
when it's listening.

One bug was worth the testing: setting the logger's clock with the "UTC" flag
the newer vendor software uses pushed every timestamp a year into the future,
because that bit overflows into the year field of the records.

## What we could have done better

Windows wasn't needed. The vendor's *files* were essential: the command format,
the 600 baud wake-up and the °C calibration table all came from reading them.
Actually *running* the software, under Wine and then in a Windows VM, only
confirmed what we already knew. Worse, when that failed too, Claude concluded
the logger was broken. The real problem was the short listening window after
plug-in, and a replug moments before testing would probably have skipped steps
3 and 4 entirely.

If I wrote it up as a skill for the next silent USB gadget, it would be:

1. **Power-cycle first.** Unplug, start the capture or script, then plug in and
   talk straight away. It's the cheapest experiment there is.
2. **Read before you run.** Unpack the vendor installer and read its code for
   commands, baud rates and wake-up sequences before booting another OS.
3. **Capture whatever does work.** If anything gets a reply, record the traffic
   with usbmon and keep the raw bytes.
4. **Don't call it broken** until a fresh battery *and* a timed replug have
   both failed.
5. **Keep the raw dump.** Decode from a saved `.bin`, so a parser bug never
   costs you data.

As far as I can tell, nobody had published this protocol before. If you have a
MicroLite gathering dust, I'd love to hear whether it works for you.
