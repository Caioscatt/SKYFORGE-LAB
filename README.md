<p align="center">
  <img src="docs/img/logo.png" width="120" alt="SKYFORGE LAB logo">
</p>
<h1 align="center">SKYFORGE LAB</h1>
<p align="center"><b>Design. Simulate. Launch.</b><br>Draw a sounding rocket, build it in 3D, fly it, and get a full report. All in one program.</p>
<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/Caioscatt/SKYFORGE-LAB?label=version&color=3E6BF2" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20Linux-1c2b4a" alt="Windows, macOS, Linux">
  <img src="https://img.shields.io/badge/languages-English%20%7C%20Italiano-1c2b4a" alt="English and Italian">
</p>
<p align="center"><b>English</b> · <a href="README.it.md">Italiano</a></p>

<p align="center"><img src="docs/img/hero.gif" width="800" alt="SKYFORGE LAB in action: drawing, 3D CAD, flight, airbrakes and Monte Carlo"></p>

<p align="center"><a href="docs/presentation.mp4">▶ Watch the full presentation (1:19)</a></p>

## Download

Get it from the **[latest release](../../releases/latest)**.

| Your computer | File | How to install |
|---|---|---|
| Windows 10 / 11 | `SKYFORGE_Setup_….exe` | Double-click it and choose a folder |
| macOS, Linux | `SKYFORGE_…_Mac_Linux.zip` | Unzip it, open the Terminal, type `bash ` and drag in `installa_mac.command` or `installa_linux.sh` |

You need an internet connection for the installation. Python and the libraries are set up for you.
Windows may say "unknown publisher", because the installer is not signed with a paid certificate: click **More info → Run anyway**.

### You need a key

SKYFORGE LAB runs with a personal key, one per computer.

1. Install it. The program shows your **computer code** (like `ABCD-EFGH-2345`).
2. Send me the code and your name. My e-mail is on my GitHub profile: **[@Caioscatt](https://github.com/Caioscatt)**.
3. Paste the key I send back. Done, and it works offline.

Without a key you can still open the program and look around.

## What it does

| | |
|---|---|
| **Design** | Draw the rocket part by part, or give an altitude and let the program propose one. Stages, side boosters, motor clusters, airbrakes. Opens and exports OpenRocket `.ork` files |
| **Real parts** | Commercial motors, a searchable catalogue of off-the-shelf parts, screws and flanges, your own STEP files |
| **3D and 2D CAD** | The whole rocket in 3D, down to the screws, with STEP export and drawings |
| **Flight** | Its own flight engine while you draw, RocketPy for 6-degree-of-freedom flights and Monte Carlo |
| **Checks** | Stability of every stage, fin flutter, loads, joints, heating, rail exit, competition rules |
| **3D flight** | Watch the launch over the real terrain, with separations and parachutes, and save it as a video |
| **Weighed masses** | Type what your parts really weigh: mass, CG, margin and altitude follow |
| **Versions** | Save versions of a rocket and compare two of them side by side |
| **Real flights** | Load your flight computer data and compare it with the simulation |
| **Learn** | Ten short video lessons on how rockets work, with subtitles in English and Italian |

<table>
<tr>
<td width="50%"><img src="docs/img/builder.png" alt="SKYFORGE Builder with a rocket in 3D"><br><sub>SKYFORGE Builder: numbers update while you draw</sub></td>
<td width="50%"><img src="docs/img/versions.png" alt="Two versions of a rocket compared"><br><sub>Two versions compared: what changed and what it costs</sub></td>
</tr>
<tr>
<td><img src="docs/img/masses.png" alt="Table of weighed masses"><br><sub>Weighed masses</sub></td>
<td><img src="docs/img/lessons.png" alt="The lessons page"><br><sub>Ten lessons, from zero</sub></td>
</tr>
</table>

## How accurate is it

Checked on **26 real flights** with commercial motors, taken from the RASAero II examples, from 1,090 m to 17,243 m and up to Mach 3. The average altitude error is about **7%** (6.5% or 7.3%, depending on the surface finish you choose), and 21 flights out of 26 are within 10%. RASAero II gets 6.5% on the same flights. The full table is in the program's Guide.

These are estimates. Always check your design, follow the rules of your launch site, and let experienced people review it before you fly.

## Updates

When a new version is out, the Home page shows what is new and an **Update now** button. The program checks the author's signature, swaps the files and opens again. Your rockets, projects, settings and key stay as they are. If something goes wrong, it goes back to the version you had. You can turn the check off in Settings.

## Licence and credits

© 2026 Caio Scattolini, developed for **Aurora Rocketry**, the student rocketry team of the University of Bologna. This is not open-source software: the terms are in [LICENZA.txt](LICENZA.txt) (in Italian). In short: you can use it with your key, you cannot redistribute it, and it comes with no warranty.

SKYFORGE LAB works with [RocketPy](https://github.com/RocketPy-Team/RocketPy) (MIT) and [three.js](https://threejs.org) (MIT), and can use OpenRocket and RASAero II if you have them. Each has its own licence and authors.
