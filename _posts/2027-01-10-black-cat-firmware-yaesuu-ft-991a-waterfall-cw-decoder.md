---
title: Black Cat gives the Yaesu FT-991A a bigger waterfall, a CW decoder and an SWR graph
date: 2027-01-10
excerpt: Black Cat is unofficial firmware for the Yaesu FT-991A.
source: R3NB
sourceurl: https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware
tags:
- post
- Firmware
- Yaesu
---
*By R3NB*

When I bought my first transceiver, a Yaesu FT-991A, I never had to decide which radio to turn on. HF, two meters, 70 centimeters. Whatever band I felt like working, I reached for the Yaesu.

Then an Icom IC-7300 found its way into my shack. Little by little, it took over HF, leaving the Yaesu on VHF and UHF. When I bought an IC-9700 as well, I started thinking it might be time to sell the 991A.

I was a little reluctant to part with my first rig, though. What would it take to get me reaching for the Yaesu again on HF? I knew where I’d start. After using the 7300, those 29 rows of waterfall under the spectrum trace on the 991A looked awfully small. And did they ever scroll slowly.

Around that time I came across some custom firmware for the Icom IC-705. I suppose a little professional pride kicked in. I used to be a software engineer. If those guys could get their Icom to do what they wanted, surely I could make the waterfall on my Yaesu a little taller?

So instead of writing a for-sale ad, I wrote a spec for an FT-991A emulator.

![Black Cat on a Yaesu FT-991A](https://assets.midnightcheese.com/amateur-radio-daily/images/black-cat/radio.jpg)

*Black Cat on my FT-991A. The bottom keys are hidden, leaving the S-meter in view. Photo by R3NB.*

## Borrowing a look from the FT-710

I decided early on that I wouldn’t shrink the digits on the main VFO to make room for a bigger waterfall. I did have my eye on a different typeface, though.

I liked the way Yaesu had started drawing the frequency digits on its newer rigs. Even on two radios as different as the FT-710 and the little FT3D handheld, I could spot that familiar style right away. To me, those digits were almost a telltale sign of fresh firmware. I wanted them on my 991A, too.

Black Cat now defaults to the FT-710 style. If you prefer the original digits, press and hold the frequency readout and select 991 on the V FONT button.

As for the extra room, I found it at the bottom of the screen. Those four soft keys were clearly stealing space from the waterfall.

With Black Cat, tap the waterfall and the keys disappear. Tap it again and the S-meter goes away too. One more tap brings everything back.

There’s room for 122 rows of waterfall even with the spectrum trace still visible. Hide the trace as well and you get 151 rows, just over five times the original height. The frequency readout is as big as ever.

On a busy band, I like to switch to FIX. Say I’m listening on 14.200 MHz and see a station 10 kHz higher. As I tune up to it, the cursor moves across the screen. The station stays in the same column as its earlier transmissions. In FREE mode, the tuning cursor stays in the center instead.

At wider SPAN settings, I can still see the effect of the receiver filters in FIX mode. Signals look weaker toward the edges of the spectrum.

![Waterfall controls in the emulator](https://assets.midnightcheese.com/amateur-radio-daily/images/black-cat/fix.png)

*The waterfall controls in the emulator. FIX keeps the frequency scale stationary. FAST changes the sweep rate.*

Sometimes I’d switch on the preamp and the whole waterfall would light up, making weak traces hard to pick out. Now I press and hold the waterfall, select WF REF and turn it down a little with the MULTI knob. The old rows stay on screen just long enough for me to see whether I’ve overdone it. Receiver gain stays where I set it.

## The ×8 button

One early build had a speed selector that went all the way up to ×8. I tried ×1, switched to ×8 and waited for the difference to become obvious. It never did.

I’d made the display redraw more often. The radio was feeding it fresh measurements at much the same rate as before. Getting a useful FAST setting meant going beyond the display firmware and changing the way the main processor handled the sweep.

One thing I really appreciated about the emulator was being able to feed the same signal into the radio’s display software as often as I liked.

I used AI extensively to help me reverse engineer the factory firmware, write the modifications and build the emulator. Every build that made it to hardware testing, including the current 2.1 exp release, went on my own FT-991A.

## When the band is sending nothing but E and I

The experimental CW decoder has given me readable copy at up to 40 WPM with a test generator. It has also managed to copy a remarkable number of Es and Is on an empty frequency.

That’s why I left the signal trace, threshold and keying decisions visible above the decoded text. If you try it on the air, I’d especially like to hear how it handles weak signals, fading and a second station close by. A short video showing the trace and the text together would help. I’d like to add manual threshold adjustment and explore moving the decoder into the radio’s digital signal processor.

![CW decoder in the emulator](https://assets.midnightcheese.com/amateur-radio-daily/images/black-cat/cw.png)

*The CW decoder in the emulator with a simulated test signal.*

## A new job for the tuning knob

Black Cat 2.1 exp adds an SWR graph. Hold the main frequency digits and tap SWR GR. The radio switches to CW-USB and uses the span you were already watching. Hold the microphone PTT to sweep up to 21 frequencies. Release it to stop.

The sweep transmits RF. Check the load, CW power and both frequency limits before pressing PTT. Make sure you’re authorized to transmit across the entire span. The radio stays in CW-USB when you leave the graph.

After a sweep, turn the tuning knob to read SWR along the curve. A small ≈ tells you the value is estimated between measurements. MIN takes you to the lowest measured point. The readings come from the radio’s own SWR circuitry.

Why Black Cat? I named the firmware after my favorite cat. Funny how much time I now spend with the one radio in my shack I was going to sell.

You can [watch the version 2.0 demo](https://www.youtube.com/watch?v=xSyH_vOo4ho) or visit [Black Cat on GitHub](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware) for the 2.1 exp download, installation instructions and [SWR guide](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/blob/main/docs/swr.md).

Black Cat is unofficial firmware for the FT-991A only. Version 2.1 exp requires a matched pair of MAIN and TFT files. Installation is at your own risk. A failed update can leave the radio inoperable, and USB recovery isn’t guaranteed.