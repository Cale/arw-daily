---
title: 'Antennaut 0.8: A Radio Workspace with 297 Decoders'
date: 2026-12-14
excerpt: It drives an RTL-SDR, HackRF and other SDRs.
source: Antennaut
sourceurl: https://www.google.com/url?q=https://antennaut.com&source=gmail&ust=1796886238008000&sa=E
tags:
- post
---
*The following is a message from the creator of Antennaut:*

[Antennaut](https://www.google.com/url?q=https://antennaut.com&source=gmail&ust=1796886238008000&sa=E) is a free radio app that runs in Chrome and Edge, with desktop builds for Windows, macOS and Linux. It drives an RTL-SDR, HackRF and other SDRs, and its decoders also take the audio of any receiver through the line input or microphone, so an SDR is optional.

Version 0.8 has 297 working decoders, over 640 nodes and over 330 ready-made apps in 35 categories, more than 110 of them with a demo signal to try without a radio. The engine is written in Rust and compiled to WebAssembly, and every app is a graph of nodes you can open, copy and change.

### New in this version

A Probe app that takes frequencies, ranges or bands, tries every decoder that fits and reports what decodes where, with voice detection for analog channels; ARDOP, mioty and LR-FHSS decoders; and remote SDR by link, where a phone scans a QR code on the computer and listens to its SDR.

It is free, needs no account and works offline. The GPL-derived decoders are already published as a separate open-source pack, and the rest of the code opens at version 1.0. It is a beta and much of it has only been tested on simulated signals, so reports from the air are very welcome.