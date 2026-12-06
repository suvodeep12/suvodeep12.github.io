---
title: ESP32 AC Control
slug: esp32-whirlpool-ac
status: In progress
summary: Decoding a non-Wi-Fi Whirlpool inverter AC's infrared protocol with an ESP32, from verified 112-bit captures to a first successful transmission.
order: 7
placement: featured
presentation: evidence
preview: none
sourceUrl: https://github.com/suvodeep12/esp32-whirlpool-ac
related: []
---

My bedroom AC has no Wi-Fi. Instead of buying a smart plug or running a Raspberry Pi, I set out to control it with a few-dollar microcontroller.

## What I built

- Receiver firmware that captures the remote's 112-bit frames and rejects incomplete or checksum-invalid ones.
- A transistor-driven 940 nm IR emitter and a manual one-shot transmitter prototype.
- A first successful transmission that changed the running AC from 25 °C to 24 °C.

## Engineering notes

The hardware is an ESP32, a KY-022 receiver and a 940 nm emitter, with no cloud account or always-on PC. Each claim in the repository is backed by an evidence table of what was observed, and wider controls and long-term reliability are marked as unverified until tested.
