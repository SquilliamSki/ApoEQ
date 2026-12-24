<div align="center">

<img src="assets/logo.png" width="112" alt="ApoEQ logo">

# ApoEQ

**A modern, friendly front end for Equalizer APO on Windows.**<br>
Tune your headphones, speakers and mics, keep every version of your EQ, and find out by ear whether it really sounds better.

[![Latest release](https://img.shields.io/github/v/release/SquilliamSki/ApoEQ?label=latest&color=ff7a5c)](https://github.com/SquilliamSki/ApoEQ/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-3ddc97)
![Needs Equalizer APO](https://img.shields.io/badge/needs-Equalizer%20APO-555)

[**Download the latest version**](https://github.com/SquilliamSki/ApoEQ/releases/latest) · [Install](#install) · [Features](#features) · [FAQ](#faq)

<img src="assets/screenshots/main-dark.png" width="900" alt="ApoEQ main window in the dark theme">
<br><sub>Screenshots show sample presets and devices.</sub>

</div>

## What is ApoEQ?

[Equalizer APO](https://sourceforge.net/projects/equalizerapo/) is a free, system-wide equalizer for Windows, but on its own it's a text file. ApoEQ gives it a clean, modern window: drag the curve, import a headphone correction from AutoEq in a few clicks, give each device its own preset, and switch presets automatically when a game starts.

It's made to replace Peace and sits on top of the Equalizer APO you already have. It keeps its EQ in its own file and backs up Equalizer APO's config before every change, so your existing setup is never lost.

## Features

### Shape your sound
- **Parametric EQ you can drag.** Move a band on the graph, scroll to change its width (Q), double-click to add one. A small editor floats next to the band for exact frequency, gain and Q.
- **Every common filter type:** peak, low and high shelf, low and high pass, band pass, notch and all pass.
- **Both ears or each ear.** Use one curve for both channels, or separate left and right bands.
- **No clipping surprises.** Automatic preamp from the curve's loudest point, or set it yourself, with a clipping readout.
- **EQ on or off in one click,** level-matched by default so the louder version doesn't win just for being louder.

### Get a great starting point
- **AutoEq built in.** Search the AutoEq database by headphone name and use a correction curve with one click.
- **Import filter files** from AutoEq (`ParametricEQ.txt`), REW or any Equalizer APO filter file. ApoEQ shows the filters and the curve before you import.

<p align="center"><img src="assets/screenshots/autoeq.png" width="760" alt="Searching AutoEq for a headphone"></p>

### The right EQ in the right place
- **A preset per device.** Headphones and speakers each keep their own EQ, or use one preset everywhere.
- **Mics too.** Give a microphone its own preset; it only affects what that mic records.
- **Per-app switching.** Pick a preset for a game or app, and ApoEQ switches to it while that app runs (or only while it's in front), then switches back a few seconds after it closes.
- **Quick switching** from the tray icon, or with a global keyboard shortcut for each preset.

<p align="center"><img src="assets/screenshots/apps.png" width="760" alt="Choosing presets for apps"></p>

### Never lose a good version
- **Full history for every preset.** Undo and redo freely; editing after an undo starts a branch and keeps the old path.
- **Compare any two versions.** See an old curve dashed over the current one, with a list of exactly which bands changed.

<p align="center"><img src="assets/screenshots/history.png" width="760" alt="History of a preset with a comparison"></p>

### Trust your ears: the blind test
Is your new EQ really better, or just different? Pick two or more sounds (your EQ, Flat, other presets or old versions) and ApoEQ plays them in a random order at matched loudness. The screen shows nothing about which sound is playing. Press **Space** whenever you like what you hear. At the end you get the votes for each sound and how likely the result is to be luck.

You can set the number of rounds, how often it switches (or switch yourself), and fade or quick cut. The defaults work fine if you'd rather not.

<p align="center"><img src="assets/screenshots/blind-test.png" width="760" alt="Blind test results"></p>

### Made to live with
- **Dark and light themes,** or follow Windows.
- **Starts with Windows** straight into the tray, if you want it to.
- **Updates itself.** ApoEQ tells you when a new version is out and installs it with one click. You can turn that off.
- **Your presets are plain files,** one per preset, so they're easy to back up or sync.

<p align="center"><img src="assets/screenshots/main-light.png" width="760" alt="ApoEQ in the light theme"></p>

## Install

**1. Install Equalizer APO first.** Download it from [SourceForge](https://sourceforge.net/projects/equalizerapo/). Its Configurator asks which devices to use: tick your headphones' output (or DAC) and your speakers, plus any mic you want to EQ under **Capture devices**. Restart Windows when it asks. Already using it with Peace? You're set.

**2. Download ApoEQ.** On the [latest release](https://github.com/SquilliamSki/ApoEQ/releases/latest), under **Assets**, download `ApoEQ_<version>_x64-setup.exe`. (Skip `latest.json`; that's for the updater.)

**3. Run the installer.** It installs for your Windows user only and doesn't need admin rights.

> **Windows may say "Windows protected your PC".** That's SmartScreen. It shows up because ApoEQ isn't code-signed yet, and Windows warns about any new app without a paid signing certificate. Click **More info**, then **Run anyway**. If you'd rather not, that's fair too.

**4. Open ApoEQ.** It finds Equalizer APO and connects. If Peace or another tool is also adding an EQ, ApoEQ offers to switch it off so the two don't stack (you can turn it back on later in Settings).

**5. Start tuning.** Search AutoEq for your headphones, or start from Flat and drag. The light at the top turns green when your EQ is playing.

## FAQ

**Do I still need Equalizer APO?**<br>
Yes. Equalizer APO does the audio processing; ApoEQ is the window you control it with. A device that doesn't have Equalizer APO switched on won't hear any change.

**I changed the EQ but hear no difference.**<br>
Check three things: the light at the top of ApoEQ is green, the preset you're editing is the one playing (if not, a banner offers **Use**), and your device is ticked in Equalizer APO's Configurator with Windows restarted since.

**ApoEQ says it can't write to the config folder.**<br>
Equalizer APO keeps its config in `C:\Program Files\EqualizerAPO\config`, which Windows protects. Either run ApoEQ once as administrator, or give your Windows user **Modify** rights on that folder (right-click > Properties > Security). Peace needs the same.

**Will it mess up my Peace setup?**<br>
No. ApoEQ writes its EQ to its own file (`ApoEQ.txt`) and adds one include line to Equalizer APO's `config.txt`, after backing it up. Other tools' lines are switched off only if you agree, by commenting them out, and Settings can turn them back on. Peace presets can't be imported yet.

**Can I EQ one app and leave the rest alone?**<br>
Not separately: Equalizer APO works per device, so while an app's preset is on, everything playing on that device hears it.

**Does it work with mics?**<br>
Yes. Tick the mic under **Capture devices** in Equalizer APO's Configurator and restart Windows. ApoEQ warns you if a mic with a preset isn't set up.

**Does it need the internet?**<br>
Only for the AutoEq search (the list is downloaded and kept for a week) and for checking updates. Everything else works offline.

**Where are my presets and settings?**<br>
In `%APPDATA%\com.squilliamski.apoeq\`. Backups of Equalizer APO's config go to an `ApoEQ backups` folder next to `config.txt`, and Settings can restore them.

**How do I uninstall it?**<br>
First open Settings and choose **Disconnect**, which puts Equalizer APO's config back the way it was and leaves your presets alone. Then uninstall ApoEQ from Windows Settings > Apps.

## Early days

ApoEQ is new and has mostly been used on one PC so far. The core EQ works well; newer parts such as mics, per-app switching and the updater have seen little real-world use yet. If something doesn't work, please [open an issue](https://github.com/SquilliamSki/ApoEQ/issues) saying what you did and what happened.

## Who runs this repo?

Claude does! When a new version gets the thumbs up from ApoEQ's developer, Claude kicks off an automated build that tests it, packages it and publishes it here. Claude writes the patch notes too.

## Credits

- [Equalizer APO](https://sourceforge.net/projects/equalizerapo/) by Jonas Thedering does the audio processing.
- Headphone corrections from [AutoEq](https://github.com/jaakkopasanen/AutoEq) by Jaakko Pasanen (MIT licence).
- Built with [Tauri](https://tauri.app/) and [Svelte](https://svelte.dev/).
