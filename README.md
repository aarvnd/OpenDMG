<p align="center">
  <img src="assets/icon-256.png" width="128" height="128" alt="OpenDMG icon">
</p>

<h1 align="center">OpenDMG</h1>

<p align="center">
  A free store for open source Mac apps.<br>
  Browse more than 1,600 apps and install them with one click, straight from each developer's GitHub release.
</p>

<p align="center">
  <a href="https://github.com/aarvnd/OpenDMG/releases/latest/download/OpenDMG.dmg"><b>Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://opendmg.app">opendmg.app</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/aarvnd/OpenDMG/releases">All releases</a>
</p>

<p align="center">
  <img src="assets/home.png" width="860" alt="The OpenDMG home screen: a row of category rings, tall covers for popular apps in each app's own colours, and a floating tab bar">
</p>

## What it does

- **One click to install.** Press Get. OpenDMG downloads the app from its developer's GitHub release, checks it, and puts it in your Applications folder.
- **Checked before it runs.** Every download is compared with a SHA-256 fingerprint when the developer publishes one, its code signature is verified, and macOS Gatekeeper stays switched on.
- **Updates that respect you.** Apps you installed with OpenDMG update by themselves. An app that is open is never closed without asking.
- **Your apps in one place.** The Library lists the catalog apps you already have, with their updates.
- **No account. Nothing tracked.** OpenDMG sends nothing about you to anyone.
- **Day and night.** The store follows your Mac's light and dark appearance.

<p align="center">
  <img src="assets/app-page.png" width="420" alt="An app page: a cover in the app's colours, its facts, and a short summary written on the Mac">
  <img src="assets/category.png" width="420" alt="A category with its apps">
</p>

## Apple Intelligence, on your Mac

On a Mac with Apple Intelligence (macOS 26 or newer), OpenDMG uses the model that is part of macOS. Everything runs on your Mac: nothing you type or read is sent to OpenDMG or to anyone else. On other Macs these features are not shown, and the store works the same without them.

- **In short.** What an app does, in two or three plain sentences.
- **What's New in three lines.** Long release notes, shortened. The full notes stay right below.
- **Ask.** Type a need such as "record my screen as a video" in the search field and get fitting apps from the catalog.
- **Compare.** Two apps side by side: their facts, and how they differ.
- **Set up my Mac.** Say what you use your Mac for and get a short list of apps to install together.

The model only writes text. Versions, sizes, licenses and every check before an install come from the catalog and from macOS, never from the model. One switch in Settings turns all of it off.

<p align="center">
  <img src="assets/ask.png" width="420" alt="Asking in plain words: three screen recorders suggested for 'record my screen as a video'">
  <img src="assets/categories.png" width="420" alt="All categories">
</p>

<p align="center">
  <img src="assets/home-light.png" width="860" alt="The home screen in the light appearance">
</p>

## Install

1. [Download OpenDMG.dmg](https://github.com/aarvnd/OpenDMG/releases/latest/download/OpenDMG.dmg).
2. Open it and drag OpenDMG into Applications.
3. Open OpenDMG.

OpenDMG is signed with a Developer ID and notarized by Apple, so it opens without a warning.

**Needs:** macOS 14 or newer, on Apple silicon or Intel. The Apple Intelligence features need macOS 26 or newer and a Mac that supports Apple Intelligence.

## Verify your download

Each release lists the SHA-256 fingerprint of its files. To check yours:

```
shasum -a 256 ~/Downloads/OpenDMG.dmg
```

## Questions and problems

Open an [issue](https://github.com/aarvnd/OpenDMG/issues) and describe what happened and which version you use, or write to [support@opendmg.app](mailto:support@opendmg.app).

To suggest an app for the catalog, use the form on [opendmg.app](https://opendmg.app/#submit) or "Submit" in the app. It asks for your email so you get a mail when your suggestion arrives and another with the answer; the address is deleted one week after the decision.

## About

OpenDMG is designed and built by **Arvind Kumar** ([@aarvnd](https://github.com/aarvnd), [arvind.codes](https://arvind.codes)).

This repository holds the releases of OpenDMG. The apps in the catalog belong to their own developers and are downloaded from their own GitHub releases.

<sub>The first version of the catalog was imported from the <a href="https://github.com/jaywcjlove/awesome-swift-macos-apps">awesome-swift-macos-apps</a> list by jaywcjlove (CC BY 4.0). OpenDMG is an independent project and is not affiliated with Apple.</sub>

© 2026 Arvind Kumar. All rights reserved.
