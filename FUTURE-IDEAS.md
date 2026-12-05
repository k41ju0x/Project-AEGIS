# 🧭 Project AEGIS — Future Ideas Backlog

**Updated:** December 5, 2026  
**Status:** Registry and backlog of active, delivered, ordered and parked projects. Number assignment alone is **not** approval to build, purchase hardware, or add a GitHub Projects board card.

## Numbering policy

- **One canonical AEG ID per distinct project.** An ID is permanent once assigned; renaming a project does not create a new ID.
- The authoritative source for IDs and status is [PROJECTS.md](PROJECTS.md). GitHub **issue numbers** are not project IDs: for example, issue #5 belongs to **AEG-002**.
- Project NEXUS and APEX stay architecturally separate; APEX is not assigned a new AEG number here.

## Registered projects — current and previously approved concepts

| AEG ID | Canonical name | Status | Notes |
|---|---|---|---|
| AEG-001 | Project NEXUS | Existing / separate | Home-lab repository; review tracked in [issue #1](https://github.com/k41ju0x/Project-AEGIS/issues/1) |
| AEG-002 | Meshtastic — RAK4631 | Kit delivered; USB and local telemetry passed | Planning [#2](https://github.com/k41ju0x/Project-AEGIS/issues/2), build [#5](https://github.com/k41ju0x/Project-AEGIS/issues/5) |
| AEG-003 | Pwnagotchi | **Completed November 7, 2026**; optional follow-ups documented | [Issue #3](https://github.com/k41ju0x/Project-AEGIS/issues/3) · [Build journal](projects/pwnagotchi/docs/build-journal.md) |
| AEG-004 | Portable LattePanda Remote Access Device | Original Sigma 32GB SSD + Wi-Fi bundle ordered; shipment pending | Portable headless\/GUI remote administration and assessment device; [issue #4](https://github.com/k41ju0x/Project-AEGIS/issues/4) |
| AEG-005 | ESP32 Marauder Lab | **Completed December 5, 2026** — setup and recording workflow verified | [Scope](projects/esp32-marauder/README.md) |
| AEG-006 | Tactical Control Terminal | v0.6 kiosk deployed; standalone v0.7 radio manager validated, Flask integration pending | [Issue #6](https://github.com/k41ju0x/Project-AEGIS/issues/6) |
| AEG-007 | RFID/NFC Security Lab | Parked | [Notes](projects/rfid-nfc/README.md) |
| AEG-008 | OpenWrt Rogue AP / DIY Wi-Fi Pineapple Lab | Parked | GL.iNet/OpenWrt controlled assessment and defenses; [notes](projects/openwrt-rogue-ap/README.md) |
| AEG-009 | Custom Reconnaissance Toolkit | Parked | [Notes](projects/custom-recon-toolkit/README.md) |
| AEG-010 | ESP32 GPS Wardriver | Parked | [Scope](projects/esp32-gps-wardriver/README.md) |
| AEG-011 | Ethernet Assessment Appliance | Parked | LAN Turtle / Shark Jack-inspired authorized research; [notes](projects/ethernet-assessment-appliance/README.md) |
| AEG-012 | Evil Twin Defense Lab | Parked | [Notes](projects/evil-twin-defense/README.md) |
| AEG-013 | Web Application Security Lab | Parked | [Notes](projects/web-app-security/README.md) |
| AEG-014 | IoT Security Research Platform | Parked | [Notes](projects/iot-security-research/README.md) |
| AEG-015 | Flipper Zero Development Lab | Parked | [Notes](projects/flipper-development/README.md) |
| AEG-016 | AEGIS Sentinel — Desktop AI Companion | Deferred; hardware received | [Notes](projects/aegis-sentinel/README.md) |
| AEG-017 | Pico Ducky / HID Research | Parked | [Notes](projects/pico-ducky/README.md) |
| AEG-018 | Dedicated Wireless Analysis Station | Parked | Portable Wi-Fi/BLE observation and diagnostics |
| AEG-019 | Standalone Network Diagnostics Console | Parked | Touchscreen or headless network-health, DNS and interface diagnostics |
| AEG-020 | AEGIS Project Telemetry Integrations | Parked | Read-only status summaries across separate AEGIS systems |

## Consolidated remote access scope — AEG-004

My **AEG-004 Portable LattePanda Remote Access Device** will be a portable, primarily headless authorized assessment/administration device, with a GUI available when needed. The original LattePanda Sigma 32GB with bundled SSD and Wi-Fi was ordered November 8, 2026; shipment was estimated at five weeks. It is the single planned LattePanda remote-access device. Potential future design research includes Kali on local storage, WireGuard or authenticated reverse-SSH, reliable recovery, logging, defensive detection testing, cooling and an external battery option. The previous eight-hour battery target is a **design goal, not a validated specification**.

I am not planning a second remote-access platform. AEG-005 ESP32 Marauder and AEG-010 ESP32 GPS Wardriver are separate projects; the Marauder setup and recording workflow was completed December 5, 2026. The Sigma hardware is already ordered; additional enclosure, power and accessory purchases remain deferred pending requirements and power planning.

## Backlog management rules

1. Record the AEG number **when an idea is first registered**; consult [PROJECTS.md](PROJECTS.md) first.
2. Assign each distinct idea exactly one unique ID. The next unused number is **AEG-021**; maintain the consecutive sequence for future registrations.
3. A numbered idea may stay *Parked* indefinitely. Do **not** automatically create an issue, board card, branch, or purchase request merely because it has a number.
4. Prefer combining overlapping objectives into one project before assigning another ID. Keep redirects for historical links.
5. Perform active research only on owned/explicitly authorized systems, and publish sanitized engineering evidence.
6. Keep Project NEXUS separate from APEX.

## Current execution focus

- **AEG-003:** Completed November 7, 2026; capture, power and wireless-management evidence and deferred follow-ups are documented.
- **AEG-002 + AEG-006:** RAK4631 delivered and initial USB/telemetry validation passed; integrate the already-tested radio manager into the Tactical Control Terminal Flask backend next.
- **AEG-016:** Hardware received; companion build deferred.
- **AEG-004:** Original Sigma 32GB bundle ordered, awaiting shipment; design and testing not started.
- **AEG-005:** Completed December 5, 2026; USB operation, WiFi reconnaissance, FAT32 SD recording and computer readback verified. Optional follow-ups are documented in its project README.
- **AEG-007–AEG-015 and AEG-017–AEG-020:** Parked, without new procurement or GitHub Project board items.
