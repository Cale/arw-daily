---
title: 'Waveshed: Easy RF Coverage Maps for any Location'
date: 2026-12-11
excerpt: Draw radio coverage maps over real terrain.
source: Waveshed
sourceurl: https://waveshed.io/
tags:
- post
- Maps
- RF Coverage
---
*The following is a message from [Waveshed](https://waveshed.io/):*

Who hasn't tried to figure out what RF coverage a site would give, or how far one can see from a summit? The usual answer was desktop software, terrain files to download and a tedious setup before you saw a single map. I wanted a quick way to answer those questions without installing anything, so I built Waveshed.
 
[Waveshed](https://waveshed.io/) is a free website (waveshed.io) that draws radio coverage maps over real terrain. You drop a transmitter on the map and enter your frequency, antenna height and power. A few seconds later it shows you where the signal should reach and how strong it'll be. It uses the Longley-Rice (ITM) propagation model. If you only want to know what an antenna can see, there's a plain line-of-sight mode too, which is handy for picking a SOTA summit or checking a microwave path.
 
Everything runs in your browser on your own graphics card (or on your CPU if your browser can't use it). You don't need an account. The terrain data covers the whole world at about 30 m, and it's finer in some places: around 10 m in the US and even 2 m in Switzerland. A run can reach out to 500 km. Keep in mind that every bit of that terrain has to come down to your browser first. Fine resolution over a long range quickly adds up to a big download, so the website sets sensible limits. For high resolution over large areas, I recommend the free QGIS plugin, which runs the same engine on your own computer and your own elevation data. If you want to go past the website's limits anyway, add &dev to the simulator address AFTER you picked your first location.
 
You can save the result as a picture, or as a KMZ file to open in Google Earth.
 
Since launch I've added several transmitters on one map, which makes it easy to compare two repeater sites side by side. I've also added antenna patterns, and an option that treats forests as obstacles (line-of-sight mode only).
 
A word of caution: a coverage map is only an estimate. The model knows the hills but not every building or tree line, so treat it as a planning aid and not a guarantee. Your on-air reports/measurements are still the final word.
 
[Waveshed](https://waveshed.io/) is a small one-person project, and it's still early days. If you try it on your local repeater or your favorite summit, I'd really like to hear how the map compared with what you actually heard. There's a [contact form](https://waveshed.io/contact) on the site.