---
title: 'Live Mesh Map: A Live Map and Relay Planner for Meshtastic and MeshCore LoRa Meshes'
date: 2026-12-03
excerpt: Follow Meshtastic and MeshCore LoRa mesh networks in real time on the same map.
source: F4GLD
sourceurl: http://saint-appo.fr:8105/publique
tags:
- post
- Mesh Networking
- Meshtastic
- MeshCore
---
*The following is a message from F4GLD:*

French radio amateur Olivier Parriaux, F4GLD, has released [Live Mesh Map](https://github.com/sauveteur71/live-mesh-map-world), a free, open-source (GPL-3.0) tool that follows Meshtastic and MeshCore LoRa mesh networks in real time on the same map.

It reads data from a local node or an MQTT broker and shows active and inactive nodes, RF links coloured by SNR and RSSI, traceroutes, telemetry (battery voltage, solar charging, channel utilisation) and a live traffic analyser filterable by packet type.

Its main focus is relay planning. Coverage is computed on real terrain using the Copernicus 30 m elevation model; the map ranks the best high sites by area gained (with fallback sites), answers "I have three relays, where should they go?", draws terrain profiles between two places and simulates a relay outage to show which areas would lose coverage. Calculations can be calibrated against links actually measured on the network. Nodes can be administered remotely over the air, and the map can bridge messages between Meshtastic and MeshCore. APRS and LoRaWAN (The Things Network) layers are also available.

The software self-hosts with a single command using Docker on a PC, Raspberry Pi or NAS, with no cloud dependency and a 16-language interface. It was [featured by RTL-SDR Blog](https://www.rtl-sdr.com/live-mesh-map-a-self-hosted-live-map-for-meshtastic-and-meshcore-lora-mesh-networks/) on 19 November 2026.

Live demo: [http://saint-appo.fr:8105/publique](http://saint-appo.fr:8105/publique)   
Source code and screenshots: [https://github.com/sauveteur71/live-mesh-map-world](https://github.com/sauveteur71/live-mesh-map-world)   
French edition: [https://github.com/sauveteur71/carte-live-meshtastic](https://github.com/sauveteur71/carte-live-meshtastic)