---
title: MC SDR Memory Scanner Scans Multiple SDRs at Once
date: 2027-01-05
excerpt: One receiver holds a 2 m repeater while the other scans 70 cm.
source: 
sourceurl: https://winter-voice-bdee.custommctaskbar.workers.dev/scanner
tags:
- post
- SDR
---
*The following is a message from [MC SDR Memory Scanner](https://winter-voice-bdee.custommctaskbar.workers.dev/scanner):*

One receiver holds a 2 m repeater while the other scans 70 cm

What happens when a local 2 m repeater opens while you are scanning 70 cm? I wrote [MC SDR Memory Scanner](https://winter-voice-bdee.custommctaskbar.workers.dev/scanner) in C# to let one receiver hold the conversation while a second keeps scanning. In my Windows x64 setup, the RTL-SDR Blog V4 and SDRplay RSP1B each have their own memory banks and squelch. The guide shows both receivers at 05:56 and how to select A, B or both in a web player at 07:47. The application also works with one receiver. It is commercial software with a 30-day online trial. The Windows builds are unsigned.

Each receiver can scan a separate list of saved frequencies. To compare activity, operators can view the two waterfall displays side by side or switch to a detailed view of a single receiver. The channel generator flags frequencies and modes already stored in memory so the operator can decide which entries to keep.

- Project, user manual and downloads: [https://winter-voice-bdee.custommctaskbar.workers.dev/scanner](https://winter-voice-bdee.custommctaskbar.workers.dev/scanner)
- [Demo video](https://pub-e939d76991dd4eb08d41eae5e692bf66.r2.dev/mc-sdr-memory-scanner/media/MC-SDR-60s-Sound.mp4) (1:00)
- [Tutorial video](https://pub-e939d76991dd4eb08d41eae5e692bf66.r2.dev/mc-sdr-memory-scanner/media/MC-SDR-User-Guide-Sound.mp4) (8:36)