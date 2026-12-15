Welcome to the RFpix wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><p>&lt;p align="center"&gt;
  &lt;img src="https://raw.githubusercontent.com/brandandon/RFpix/main/src/RFpix/Assets/RFpix-logo.png" alt="RFpix: images over the air" width="420"&gt;
&lt;/p&gt;</p>
<h1>Welcome to the RFpix wiki</h1>
<p><strong>RFpix sends and receives pictures over ham radio.</strong> It's free and open source (GPL-3.0), for Windows, the Mac and Linux, and it works with the stations you already talk to: analog SSTV stations running MMSSTV or QSSTV, and digital stations running EasyPal.</p>
<p><strong>Current version: 0.9.1 beta</strong> (December 13, 2026). <a href="https://github.com/brandandon/RFpix/releases/latest">Download it here</a>.</p>
<h2>Four modes in one program</h2>

Mode | For | Works with | What happens on a weak signal
-- | -- | -- | --
Analog SSTV | HF (SSB) and FM | MMSSTV, QSSTV, most SSTV programs and apps | Speckles and streaks
DRM (HamDRM) | HF (SSB) and FM | EasyPal, QSSTV | Pieces go missing; RFpix can ask for just those pieces again
RF-FM+ | FM radios: simplex or a repeater | Other RFpix stations | Its repair data makes up lost pieces; about twice as fast as DRM
RF-Hybrid | HF (SSB) | Other RFpix stations | A grainier picture rather than none, down to signals weaker than the noise


<h2>On the air</h2>
<ul>
<li><strong>December 12, 2026:</strong> a full two-way RF-Hybrid picture QSO on 80 m between KD9DD (EM48) and K0DJK (EN34), about 430 miles. 11 of 12 pictures came through, at signals from −6 to +5 dB signal-to-noise, each found, decoded and saved by RFpix on its own.</li>
<li><strong>December 9, 2026:</strong> RF-Hybrid's first picture over a long HF path: KD9DD to K0DJK, grainy but whole, at about +1 dB.</li>
<li><strong>December 4, 2026:</strong> RF-Hybrid on 6 m between KD9DD and W9BED: every picture came through complete.</li>
<li><strong>November 2026:</strong> RF-FM+ through the net's 70 cm repeater.</li>
</ul>
<h2>Help and feedback</h2>
<ul>
<li><strong>Something not working?</strong> Open RFpix's <strong>Help</strong> page: it has the troubleshooting guide and <strong>Save log for help</strong>, which puts RFpix's log in one zip file to send.</li>
<li><strong>Found a bug or have an idea?</strong> Open an <a href="https://github.com/brandandon/RFpix/issues">issue</a>.</li>
<li><strong>Testing on the air?</strong> Email your <em>Test results.csv</em>, and recordings of pictures that didn't come through, to <strong>RFpix.KD9DD@gmail.com</strong>.</li>
</ul>
<p>73 and happy picture making!</p></body></html><!--EndFragment-->
</body>
</html><p align="center">
  <img src="https://raw.githubusercontent.com/brandandon/RFpix/main/src/RFpix/Assets/RFpix-logo.png" alt="RFpix: images over the air" width="420">
</p>

# Welcome to the RFpix wiki

**RFpix sends and receives pictures over ham radio.** It's free and open source (GPL-3.0), for Windows, the Mac and Linux, and it works with the stations you already talk to: analog SSTV stations running MMSSTV or QSSTV, and digital stations running EasyPal.

**Current version: 0.9.1 beta** (December 13, 2026). [[Download it here](https://github.com/brandandon/RFpix/releases/latest)](https://github.com/brandandon/RFpix/releases/latest).

## Four modes in one program

| Mode | For | Works with | What happens on a weak signal |
| --- | --- | --- | --- |
| **Analog SSTV** | HF (SSB) and FM | MMSSTV, QSSTV, most SSTV programs and apps | Speckles and streaks |
| **DRM** (HamDRM) | HF (SSB) and FM | EasyPal, QSSTV | Pieces go missing; RFpix can ask for just those pieces again |
| **RF-FM+** | FM radios: simplex or a repeater | Other RFpix stations | Its repair data reconstructs missing pieces, delivering pictures at roughly twice the speed of HamDRM under comparable settings. |
| **RF-Hybrid: HF (SSB) | Other RFpix stations | Degrades gracefully: a grainier picture instead of a completely lost transmission, even at extremely weak signal levels. |

RF-FM+ and RF-Hybrid Both are RFpix's own modes, with publicly available technical specifications documenting how they work.

## Getting started

1. **Download** the file for your computer from [[the latest release](https://github.com/brandandon/RFpix/releases/latest)](https://github.com/brandandon/RFpix/releases/latest), under **Assets**:
   - **Windows 10 or 11:** `RFpix-Setup-…-windows.exe`. If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**.
   - **Mac (macOS 14 or newer):** `…-mac-apple-silicon.pkg` (M1 and newer) or `…-mac-intel.pkg`.
   - **Linux PC or Raspberry Pi:** `…_amd64.deb` (PC) or `…_arm64.deb` (Pi).
2. **Settings > Operator:** type your callsign and grid square.
3. **Settings > Radio:** pick your radio and how it's keyed, click **Connect**, then pick the radio's sound devices (usually *USB Audio CODEC*).
4. **TX/RX > Receive:** pick the mode your net uses and click **Start listening**.
5. **TX/RX > Send:** open a picture, pick the same mode, and click **Send**. Set the **Transmit level** so the radio's ALC barely moves.

The [[user manual](https://github.com/brandandon/RFpix/blob/main/docs/USER_MANUAL.md)](https://github.com/brandandon/RFpix/blob/main/docs/USER_MANUAL.md) walks through it all, with a setup checklist in section 3.

## Documentation

| Document | What's in it |
| --- | --- |
| [[User manual](https://github.com/brandandon/RFpix/blob/main/docs/USER_MANUAL.md)](https://github.com/brandandon/RFpix/blob/main/docs/USER_MANUAL.md) | Setting up, receiving and sending in each mode, templates and QSL cards, the gallery, website upload, logging, troubleshooting |
| [[Testing guide](https://github.com/brandandon/RFpix/blob/main/docs/TESTING.md)](https://github.com/brandandon/RFpix/blob/main/docs/TESTING.md) | What's new in each beta and what to test on the air |
| [[RF-Hybrid specification](https://github.com/brandandon/RFpix/blob/main/docs/RF_HYBRID_SPEC.md)](https://github.com/brandandon/RFpix/blob/main/docs/RF_HYBRID_SPEC.md) | The full technical description of RF-Hybrid, with a reference transmitter in Python |
| [[RF-FM+ specification](https://github.com/brandandon/RFpix/blob/main/docs/RFPIX_FM_SPEC.md)](https://github.com/brandandon/RFpix/blob/main/docs/RFPIX_FM_SPEC.md) | The full technical description of RF-FM+ |
| [[Releases](https://github.com/brandandon/RFpix/releases)](https://github.com/brandandon/RFpix/releases) | Every version, with its downloads and release notes |

## On the air

- **December 12, 2026:** a full two-way RF-Hybrid picture QSO on 80 m between KD9DD (EM48) and K0DJK (EN34), about 430 miles. 11 of 12 pictures came through, at signals from −6 to +5 dB signal-to-noise, each found, decoded and saved by RFpix on its own.
- **December 9, 2026:** RF-Hybrid's first picture over a long HF path: KD9DD to K0DJK, grainy but whole, at about +1 dB.
- **December 4, 2026:** RF-Hybrid on 6 m between KD9DD and W9BED: every picture came through complete.
- **November 2026:** RF-FM+ through the net's 70 cm repeater.

## Help and feedback

- **Something not working?** Open RFpix's **Help** page: it has the troubleshooting guide and **Save log for help**, which puts RFpix's log in one zip file to send.
- **Found a bug or have an idea?** Open an [[issue](https://github.com/brandandon/RFpix/issues)](https://github.com/brandandon/RFpix/issues).
- **Testing on the air?** Email your *Test results.csv*, and recordings of pictures that didn't come through, to **RFpix.KD9DD@gmail.com**.

73 and happy picture sending!
