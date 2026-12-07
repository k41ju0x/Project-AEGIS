# AEG-002 — Build Log

## 2026-10-26 — Battery and enclosure candidates selected
**Goal:** Support rugged enclosure and 48h endurance, with 24h verified fallback.

**Research:** Hammond 1554F2GYCL clear-lid 120×90×60mm IP-rated empty enclosure ($13.83 listed) and Adafruit #353 protected 3.7V 6600mAh pack, 69×54×18mm ($24.50 listed). No custom OLED window needed.

**Why:** Clear lid minimizes seal penetrations; protected higher-capacity pack gives 110mA theoretical average-current allowance over 48h assuming 80% usability (220mA for 24h).

**Unknown:** Battery pack polarity vs RAK19007, interior usable dimensions, radio antenna bulkhead match, exact RAK configured kit cost and actual system current/charge time.

**Observed:** Documentation only. No hardware procured or tested. Case manufacturer's empty-box rating does not certify modified build.

**Next:** Verify vendor cart, pinout and CAD interior before ordering.

## 2026-10-26 — RAK4631 architecture selected
Requirements captured: rugged, GPS, screen, 48h preferred, open-ended $250+ budget; RAK4631 and RAK19007 platform accepted.

## 2026-10-26 — Planning baseline
Established initial charter, risks, research shortlist and tests.

## 2026-10-29 — RAK4631 starter kit ordered
I ordered one WisBlock RAK4631/RAK19007 starter kit with US915 hardware selection, OLED, RAK12501 GNSS and RAK1904 sensor configuration. Recorded checkout price: $56.30 before import fees and 14–20-day shipping estimate. Physical receipt, actual included parts and functional test **not yet verified**. Previous 'no hardware procured' statements above describe the earlier October 26 planning state only.

**Next:** Inventory on arrival; photograph actual parts; confirm correct antenna, region and safe connection before powering or flashing.

## 2026-11-10 — Delivered hardware inventoried and antennas connected

**Observed:** One previously ordered RAK4631/R​AK19007 starter kit arrived and was unpacked for inspection. Inventory photographs show WisBlock base and core, GNSS module, separate OLED, antenna leads (902–928 MHz PCB LoRa, BLE, ceramic GNSS), alternate rubber antenna with SMA adapter and mounting hardware. **Not all small module SKU markings are readable in photographs**; inventory of the accelerometer and exact OLED subvariant remains to be rechecked. The OLED was **not mounted** and no soldering was performed.

With USB power disconnected, the LoRa, BLE and GNSS antennas were attached to their designated RF connectors. The alternate rubber LoRa antenna and SMA adapter were not used. Final miniature connector engagement should be inspected visually before further handling; photos cannot prove a positive snap fit.

**Boundary:** One node received; external rechargeable pack, Hammond enclosure and a second node were **not purchased or tested** as part of this hardware arrival.

## 2026-11-10 to 2026-11-11 — RAK4631 first USB serial and firmware validation

The Raspberry Pi 5 Tactical Control Terminal (AEG-006) recognized the USB-connected RAK4631 at `/dev/ttyACM0`. The Python virtual environment at `~/aegis-tct/.venv` contained Meshtastic CLI **2.7.11**.

```bash
lsusb
ls -l /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
cd ~/aegis-tct
source .venv/bin/activate
meshtastic --version
meshtastic --port /dev/ttyACM0 --info
```

**Observed:** CLI connected (`Connected to radio`), **RAK4631**, installed firmware **2.7.15.567b8ea**, role `CLIENT`, and **1 known node (self)**. No firmware flashing was needed or performed: the delivered unit was already running Meshtastic.

### Region readback, configuration and node identity

```bash
meshtastic --port /dev/ttyACM0 --get lora.region
# Initially: lora.region: 0 (UNSET)
meshtastic --port /dev/ttyACM0 --set lora.region US
# Observed setting/writing messages
meshtastic --port /dev/ttyACM0 --get lora.region
# After change: lora.region: 1 (US)
meshtastic --port /dev/ttyACM0 --get lora.modem_preset
# Observed: lora.modem_preset: 0 (LONG_FAST)
meshtastic --port /dev/ttyACM0 --set-owner "AEGIS-MESH-01"
meshtastic --port /dev/ttyACM0 --set-owner-short "AE01"
meshtastic --port /dev/ttyACM0 --info
```

**Observed:** long name `AEGIS-MESH-01` and short name `AE01` verified. The region is US and modem preset LONG_FAST. An isolated `termios.error: (5, 'Input/output error')` occurred while closing a CLI readback session; a subsequent reconnect worked and the USB path remained present. USB re-enumeration was suggested but not proved by a kernel trace.

### Initial live telemetry and position event observations

```bash
meshtastic --port /dev/ttyACM0 --listen
# Ctrl+C to stop and release serial port
```

The CLI decoded `TELEMETRY_APP` and `POSITION_APP` events from the connected device. Example `--info` metrics included battery sentinel 101 (USB/external power), voltage 4.243 V, uptime 209 s, channel utilization 0.0% and TX airtime utilization 0.046944443%.

A Python PubSub + `SerialInterface(devPath="/dev/ttyACM0")` 30-second standalone test passed: `[CONNECTED]`, node count 1, `TELEMETRY_APP` (4.253 V; uptime 365 s) and `POSITION_APP`, followed by clean completion. **These events can originate from the local node; they do not demonstrate reception from a separate mesh peer or accurate fresh GPS lock.** No precise coordinates, private keys or node IDs are published.

## 2026-11-11 — Dedicated radio-manager prototype and telemetry parsing

A new local `~/aegis-tct/src/radio_manager.py` was implemented for v0.7 development. It uses a background thread, Meshtastic serial interface, PubSub receive/lost callbacks, lock-protected state snapshot, limited safe telemetry fields and 5-second retry attempts. **This source file still resides on the Pi and is NOT yet committed to GitHub.**

First 30-second radio-manager run: `connected: true`, `node_count: 1`, `packets_observed: 2`; `device_metrics: {}` in the snapshots. A separate 60-second event-shape test verified `decoded.telemetry.deviceMetrics` twice:

```text
batteryLevel=101 voltage=4.241 uptimeSeconds=1627 channelUtilization=0.0 airUtilTx=0.06586111
batteryLevel=101 voltage=4.229 uptimeSeconds=1812 channelUtilization=0.0 airUtilTx=0.08477777
```

A defensive code change avoids overwriting existing metrics with empty telemetry. A manual edit introduced mixed tabs/spaces and then missing indentation, resulting in `TabError` (line 77) and `IndentationError` (line 78). A focused repair restored the indentation, `python -m py_compile src/radio_manager.py` passed, and the 30-second test was repeated successfully:

```text
INFO: Connecting to /dev/ttyACM0
INFO: Meshtastic connection established
connected: true
node_count: 1
packets_observed: 2
last_event.type: POSITION_APP
device_metrics: {batteryLevel: 101, voltage: 4.25, uptimeSeconds: 1872,
                 channelUtilization: 0.0, airUtilTx: 0.08477777}
error: null
Radio test finished.
```

The in-memory telemetry and event counter are **live standalone API-derived measurements**, not yet integrated with the production Flask kiosk. The dashboard continues running **v0.6** with simulated events and an intentionally hardcoded `radio_status: not_connected`. The single actual radio does not establish two-node messaging, battery endurance, BLE, OLED function or enclosure durability. The detailed debugging procedure and service inspection are in the [AEG-006 engineering journal](../tactical-control-terminal/docs/build-journal.md).

**Next:** inspect `app.py` routes; connect a single serial-owning radio manager to Flask; segregate synthetic/live histories; test disconnect/reconnect, reboot and kiosk display; copy exact tested local `radio_manager.py` into the repo; independently validate two-node communication when a second authorized node is available.

## 2026-11-11 — AEG-006 v1.0 integration and AEG-002 next steps

The RAK4631 is now the **tested local radio** in the AEG-006 AEGIS Mesh Control **v1.0 single-node baseline**, which passed physical Pi reboot acceptance 5/5: SSH recovery, automatic Flask startup, serial radio reconnection, new local telemetry, kiosk restoration. Live local event source `AEGIS-MESH-01` appears on the touchscreen. Node hardware/identity/firmware (`RAK4631`, `AEGIS-MESH-01`, `AE01`, `2.7.15.567b8ea`) were verified through production Flask. USB removal triggered connection-loss and unavailable-device errors; auto-reconnect and live telemetry recovery passed. v0.9 diagnostics verified successful-connection count 1→2, recovery count 0→1, uptime reset to 1s, and cleared error. The source snapshot is in GitHub tag `aeg-006-v1.0`.

**AEG-002 remaining qualification:** get a **fresh satellite/GNSS fix** (previous `POSITION_APP` alone is not proof), verify and install OLED module safely, test BLE phone pairing, confirm optional sensor SKU. Peer LoRa messages and real peer RSSI/SNR are untested because only one node is owned. Protected battery pack, capacity/endurance and enclosure remain unpurchased proposals. Keep the already working CLIENT/US/LONG_FAST configuration and avoid competing serial sessions with `aegis-mesh.service`.

[Full v1.0 AEG-006 acceptance](../tactical-control-terminal/docs/build-journal.md).

## 2026-11-11 — Local POSITION event and OLED GNSS satellite count observed

The user queried `http://127.0.0.1:5000/api/packets/live`, filtering locally for `packet_type == "POSITION"`. **Observed:** one `POSITION` event with `timestamp=2026-11-11T17:06:36+00:00` and `origin=local_node`. The user independently observed the attached, operating Meshtastic **OLED display** reporting **six satellites**.

**Acceptance boundaries:** OLED power/display and a six-satellite indication are verified by user's direct observation. The exact OLED module SKU and WisBlock slot were not reported; keep those inventory details pending. A valid/fresh GNSS 2D/3D fix, source of position, accuracy, and usable coordinates have not yet been verified. Do not publish location coordinates, node IDs, or other sensitive telemetry. No second node has been observed.

**Next:** ask for OLED's explicit GPS fix/lock indicator if available; verify position source and freshness using privacy-safe booleans/ages from the existing single serial-owning application. Avoid opening Meshtastic CLI concurrently with the live Flask manager.

## 2026-11-11 — Privacy-safe internal GNSS position event captured

During the ten-cycle, 30-second status-polling test, the user observed at check 5 (local 11:28:59) a new `POSITION_APP` event at `2026-11-11T17:28:45+00:00`. The `/api/status.radio.gnss` object reported `satellites=15`, `location_source=LOC_INTERNAL`, `has_coordinates=true`, `fix_type=null`, `fix_quality=null`, and `observed_at=2026-11-11T17:28:45+00:00`. At check 6 (11:29:29 local), the radio remained connected and a later `TELEMETRY_APP` event arrived; the GNSS object retained its preceding position status. User did not disclose coordinates.

**Interpretation:** internal-GNSS-sourced position report and coordinate-field presence are **verified**, with 15 reported satellites; this substantially advances GNSS acquisition acceptance. A formally determined fix dimension, fix accuracy, or verified physical coordinate correctness cannot be inferred because `fix_type` and `fix_quality` were absent. No second RF peer was involved. GNSS monitor may be stopped after sufficient observations; no repeated serial session or configuration change needed.

## 2026-11-11 — iPhone Bluetooth pairing successful

After the internal-GNSS test, the user installed/opened Meshtastic on iPhone and attempted BLE pairing with the RAK4631. The user explicitly confirmed **pairing succeeded** and **the Bluetooth connection was working**. This is the first observed successful BLE client pairing for AEG-002. No PIN value or other secrets were retained. The exact mobile app readback of firmware/configuration and persistence after reconnect were not supplied, so those finer checks remain optional. Before pairing, instructions called for stopping `aegis-mesh.service` to release USB ownership; the user's current service state and subsequent restoration have not yet been reported. Restore service, disconnect phone BLE session, and confirm Flask returns `radio.connected=true`, `error=null` and fresh telemetry without changing node configuration.

## Bluetooth-to-USB handoff acceptance — November 11, 2026

After successful iPhone-to-RAK4631 Meshtastic BLE pairing, the user followed the controlled return-to-Pi test. The production Flask radio status again reported **`Connected: True`** with **`Error: None`**, verifying that the existing USB monitoring session was restored following the Bluetooth test. The complete JSON and fresh post-handoff telemetry event were not included in this message, so those details are not asserted here.

**Accepted:** BLE pairing/connection and return to working USB serial ownership. **Remaining:** confirm accessory module SKUs, optional longer-run testing, portable battery and enclosure work, and authorized peer-to-peer LoRa messaging when a second node is available. No additional purchase needed for inventory work.

## 2026-12-05 — Enclosed LiPo operation and charging accepted (user report)

The user reported the selected battery arrived and was installed in the compact olive-green WisBlock Mini Box. The enclosure has been assembled/closed, the node powers up from the installed battery with **USB-C disconnected**, and the battery was charged until the device indicated **100%**. The user reports the Meshtastic node behaved normally during battery-powered operation. This closes the basic battery-power/charging/portable enclosure integration checkpoint. The exact purchased pack SKU/capacity and connector polarity inspection were not independently documented in this report; the displayed 100% charge state was not verified against a calibrated measurement. The enclosure is physically closed, but water resistance/IP rating has not been tested. Long-duration runtime, physical power-switch behavior, and peer-to-peer LoRa messaging remain pending separate acceptance tests.

## 2026-12-05 — Battery-powered enclosed node

User confirmed the LiPo battery was received and installed, the compact WisBlock Mini Box enclosure was closed, and AEGIS-MESH-01 boots and operates normally without USB-C power. The battery was charged until the device displayed 100%. These are user-observed functional and charge-indication results, not a calibrated capacity or endurance measurement. Exact pack SKU/capacity was not restated in this confirmation. Long-duration battery life, physical switch operation, sealed ingress resistance, and peer LoRa messaging remain unverified.

## 2026-12-05 — Power behavior and endurance test planned

User confirmed closed enclosure, installed LiPo, normal unplugged operation and charging to an indicated 100%. **Power controls:** physical side switch/button has not been connected/configured for on/off. User wakes the radio by briefly applying USB-C power, unplugs the cable, and it continues operating on battery. User reports successful shutdown through the Meshtastic phone app, but waking afterward requires USB-C. This is an accepted temporary limitation, not a validated hardware power switch. User plans to begin a battery endurance run on December 5; no exact start time, measured duration or remaining capacity supplied yet. Log future measured values separately. 24h fallback / 48h target remain unverified. Real two-node messaging and ingress sealing also pending.

## 2026-12-05 — Battery endurance test baseline (10:54 AM CST)

**User-reported test start:** Saturday, December 5, 2026 at **10:54 AM CST (America/Chicago)**, immediately after unplugging USB-C. Meshtastic reported **98% battery** at baseline. Device is operating from installed rechargeable LiPo in closed enclosure. This is a live endurance test, **not a passed endurance result**. Actual battery pack SKU/capacity remains unverified in this entry.

**Planned 12-hour sampling:** Dec 5 22:54 CST (12h); Dec 6 10:54 CST (24h); Dec 6 22:54 CST (36h); Dec 7 10:54 CST (48h). At each checkpoint record battery percentage, power status, any reset, OLED/GNSS/BLE operation, and whether a charge or USB connection occurred. No charging during test unless required for safety; note any interruptions.

**Acceptance threshold:** 24h acceptable fallback; 48h preferred. Final runtime/battery drop and capacity conclusions remain pending. USB-C is currently used for wake after Meshtastic-app shutdown; physical side power control not yet implemented.

## 2026-12-06 — 24-hour battery endurance checkpoint

**User-reported measurement:** At the approximately 24-hour checkpoint, Sunday December 6, 2026 **10:54 AM CST** (user checked around 10:55), the enclosed AEGIS-MESH-01 reported **68% battery remaining**, down from **98%** at start on December 5 at 10:54 AM. This is **30 percentage points total indicated decline**, averaging **1.25 percentage points per hour** across 24h. Previous 12h reading was 80%; the last 12h interval declined **12 percentage points**. The **minimum 24-hour endurance target is met** from user-reported readings. The preferred 48-hour target is **pending**. A simple linear projection of the 24h average suggests ~38% indicated charge at 48h, but battery percentage is not necessarily linear and this is not a measured result. User has not explicitly supplied additional load, reset, recharge, or outage observations at this checkpoint, so those are unverified. Continue to 36h checkpoint on Dec 6 at 10:54 PM CST and 48h on Dec 7 at 10:54 AM CST; record actual readings.

## 2026-12-07 — Endurance checkpoint at approximately 49h 30m

**User-reported reading:** On Monday December 7, 2026 at approximately **12:24 PM CST**, the radio displayed **41% battery**. The test began Saturday Dec 5 at 10:54 AM CST with **98%**, so approximately **49 hours 30 minutes** elapsed. Previous checkpoints: 12h **80%**; 24h **68%**; 36h **missed/not measured**. From baseline through latest check, device-indicated battery dropped **57 percentage points** over ~49.5 hours (~1.15 percentage points/hour average), not a calibrated capacity measurement. The **48h preferred runtime target is met if radio operation remained uninterrupted and no recharge occurred**. The user did not explicitly reconfirm those two conditions at this reading, so record as provisional pending confirmation. Actual 48h remaining percentage was not measured; do not interpolate as observed. Physical power switch remains unconfigured, app shutdown and brief USB-C wake remain user-accepted interim behavior. Two-node LoRa message delivery remains untested. Project status remains Testing pending remaining acceptance scope.

## 2026-12-07 — 48h endurance formally accepted and test extended

**User explicitly confirmed** uninterrupted radio operation since **2026-12-05 10:54 AM CST**, with **no charging and no restarts**. At approximately **2026-12-07 12:24 PM CST** (~49h 30m), battery indication was first **41%** and then **42%** on another reading. Small rise in displayed percentage is consistent with estimator/voltage variation; it is not evidence of charging. The node's OLED displayed about *2 days and 1 hour* uptime, corroborating continuous operation approximately; no raw device uptime log was furnished. **The 48-hour preferred endurance requirement is formally PASSED** under the user's observed workload and device-reported state. The 36h reading was not measured.

**Extension:** User elected to keep testing toward **72 hours** (2026-12-08 10:54 AM CST) and eventually stop at approximately **5% remaining** rather than deliberately forcing a full 0% discharge. Planned: record time, remaining percentage, operation/uptime and any issues at the 60h and 72h marks and again near 5–10%. Avoid deep discharge and recharge if unstable/shutting down. The 72h target is **not yet passed**, and no total lifetime claim should be inferred yet. Battery gauge is approximate. Physical power switch remains optional/deferred and actual peer-to-peer LoRa messaging remains unverified.
