# AEG-005 — ESP32 Marauder Lab

**Status:** Completed — December 5, 2026 (initial setup and recording workflow accepted)  
**Hardware:** JustCallMeKoko ESP32 Marauder v8  
**Purchase date:** November 15, 2026 (user-confirmed)  
**Listed price at purchase:** $100 USD, excluding tax/shipping; final charged amount not verified  
**Official product:** https://justcallmekokollc.com/products/marauder-v8  
**Registry:** [PROJECTS.md](../../PROJECTS.md)

## Purpose

Evaluate an ESP32-based wireless security research platform in owned or expressly authorized lab environments, focusing on wireless discovery, protocol behavior, controlled experiments and defensive monitoring.

## Completion record — December 5, 2026

The owner accepted the initial setup and recording workflow as complete. Further familiarization and experiments are optional follow-ups.

- [x] Hardware received and identified as Marauder v8; supplied WiFi antenna installed.
- [x] USB-C power, power switch, display and touchscreen menu operation verified.
- [x] Installed firmware identified as Marauder v1.20.0; no firmware update performed.
- [x] Empty 32 GB microSD formatted FAT32 and recognized by the device (30436 MB displayed).
- [x] Recon > Start WiFi produced live AP, station and probe observations.
- [x] Recon mission files created under `/recon/m0003/`: `ap_sta_0.pcap`, `obs.rlog`, `probes.rlog`, `relations.rlog` and `session.json`.
- [x] Owner checked the card on a computer, confirmed data in `session.json`, and opened the PCAP in Wireshark.

### Save/load lesson

Recon mission recordings are separate from the reusable SSID/AP lists. The Save APs test displayed `Saved APs: 0`; this did not indicate a failed Recon recording. Load SSIDs and Load APs use their respective saved list files, not the Recon PCAP or binary logs. A populated SSID/AP save/load round-trip was not verified.

### Optional follow-ups

- Verify battery-powered operation and runtime after installing the ordered cells.
- Confirm a valid GPS position fix; a reported satellite count alone does not verify positioning.
- Explore BLE, further authorized WiFi scenarios and detailed capture analysis.
- Keep raw captures, network identifiers and location data private; this completion record contains only sanitized results.

**Project boundary:** AEG-005 is independent of AEG-010 C5 Wardriver and AEG-004 remote access device. Completion covers the accepted initial setup and recording workflow, not every firmware capability.
