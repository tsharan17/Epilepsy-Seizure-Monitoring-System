<div align="center">

<img src="docs/images/banner.svg" alt="Epilepsy Seizure Alert Cap" width="100%">

# Epilepsy Seizure Alert Cap

## ***"A low-cost cap that watches for seizures and raises the alarm"***

**An open-source ESP32 wearable with one forehead EEG channel and an optional head-motion sensor.**<br>
Local alarms, a phone app over its own Wi-Fi, and a live Python analyser. The detector is tested on public seizure recordings.

[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![platform: ESP32](https://img.shields.io/badge/platform-ESP32-e7352c?logo=espressif&logoColor=white)
![python: 3.9+](https://img.shields.io/badge/python-3.9%2B-3776ab?logo=python&logoColor=white)
![app: Android, Flutter](https://img.shields.io/badge/app-Android,%20Flutter-02569b?logo=flutter&logoColor=white)
![tested on: CHB-MIT and SeizeIT2](https://img.shields.io/badge/tested%20on-CHB--MIT%20and%20SeizeIT2-6f42c1)
![status: research prototype](https://img.shields.io/badge/status-research%20prototype-orange)
![awards: four 1st prizes](https://img.shields.io/badge/awards-four%201st%20prizes-d4a017)

**[Safety](#safety-first)** · **[Evidence](#evidence)** · **[Paper](paper/iclt2026_epilepsy_alarm.pdf)** · **[Run it yourself](#run-it-yourself)**

<table>
  <tr>
    <td align="center" width="25%"><h3>🧠 Sense</h3><sub>One EEG channel, plus head motion if you add it</sub></td>
    <td align="center" width="25%"><h3>⚡ Decide on the cap</h3><sub>The alarm works with no phone, laptop or internet</sub></td>
    <td align="center" width="25%"><h3>🚨 Alert</h3><sub>RGB light, output pin and phone app</sub></td>
    <td align="center" width="25%"><h3>📊 Honest evidence</h3><sub>Replayed on public recordings, limits stated</sub></td>
  </tr>
</table>

> **What is new:** each signal is compared with *its own* recent past, so the detector needs no gain setting and no per-user
> calibration. A convulsive alarm needs brain activity **and** movement together.

</div>

---

## Contents

[Safety first](#safety-first) · [Achievements](#achievements) · [The problem](#the-problem) · [See it](#see-it) · [How it works](#how-it-works) · [Evidence](#evidence) · [Hardware](#hardware) · [Run it yourself](#run-it-yourself) · [Repository map](#repository-map) · [What is and is not verified](#what-is-and-is-not-verified) · [Roadmap](#roadmap) · [Tech stack](#tech-stack) · [Licence](#licence)

## Safety first

> [!CAUTION]
> **This is a research prototype, not a medical device.** It has not been clinically validated and must never be anyone's only
> means of seizure detection, or replace prescribed monitoring, medicine or professional care. Missed seizures and false alarms are both expected.
>
> There is **no electrical isolation**. When electrodes touch skin, power it **only from a USB battery bank**. If you or someone you care for has
> epilepsy, talk to a neurologist about suitable monitoring.

## Achievements

**Four first prizes at medical symposia in 2026**

🥇 **Confluence**, Seth GSMC and KEM Hospital, Mumbai<br>
🥇 **Auxesis**, GGMC and Sir J.J. Group of Hospitals, Mumbai<br>
🥇 **Respirare**, B.J. Government Medical College, Pune<br>
🥇 **Hridaya**, Terna Medical College, Mumbai

## The problem

Seizures can happen when nobody is watching, and clinical EEG is expensive and stays in the hospital. This project asks how far a very
low-cost cap can go, and answers with evidence instead of promises.

## See it

<table>
  <tr>
    <td colspan="2"><a href="docs/system_diagram.png"><img src="docs/system_diagram.png" alt="System: electrodes, BioAmp Pill, buffer and filter, ESP32, motion sensor, local alarm and Wi-Fi" width="100%"></a><br><sub><b>The system as built in the firmware.</b> EEG path on top, motion sensor below, alarms on the right.</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="docs/circuit_diagram.png"><img src="docs/circuit_diagram.png" alt="Circuit diagram"></a><br><sub><b>The circuit.</b> Electrodes to amplifier, buffer, filter and ESP32.</sub></td>
    <td width="50%"><a href="docs/block_diagram.png"><img src="docs/block_diagram.png" alt="Concept block diagram with cloud and caregiver features"></a><br><sub><b>The wider concept.</b> Includes ideas that are not built, such as cloud storage and SMS alerts.</sub></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    E([EEG electrodes<br/>FP1 · FP2 · ear]) --> P[BioAmp Pill<br/>LM358 · RC filter] --> M[ESP32]
    I([MPU9250<br/>head motion, optional]) --> M
    M --> L([RGB light +<br/>500 ms output pulse])
    M -->|own Wi-Fi network| A([Phone app])
    M -->|USB serial| D([Python analyser])
```

Both the firmware and the Python analyser move through four states:

```mermaid
stateDiagram-v2
    direction LR
    NORMAL --> BROWNOUT: early signs
    BROWNOUT --> BLACKOUT: active seizure
    BLACKOUT --> POST_ICTAL: recovery
    POST_ICTAL --> NORMAL
```

| State | Light | Meaning |
|---|---|---|
| **NORMAL** | 🟢 Steady green | Nothing unusual |
| **BROWNOUT** | 🔵 Blinking blue | Possible early signs |
| **BLACKOUT** | 🔴 Blinking red | Seizure alarm; 500 ms pulse on GPIO 18 |
| **POST-ICTAL** | 🟣 Blinking purple | Recovery |

### Three detectors

| Detector | How it decides |
|---|---|
| **EEG only** (`firmware/eeg_only`) | Learns the normal deviation for 90 s, then alerts at mean + 2.5σ and alarms at mean + 4.0σ, with confirmation counters |
| **EEG + motion** (`firmware/eeg_motion`) | Divides each signal by its own median over the previous 30 to 330 s. EEG **or** motion raises BROWNOUT; EEG **and** motion together for 30 s raise BLACKOUT |
| **Python analyser** (`analyzer/`) | Three markers per window: line length, delta/alpha ratio and high-frequency energy. A change needs 2 of 3, plus repeated confirmation; artefacts are skipped |

Set `DETECTOR_MODE 0` to return the EEG + motion firmware to EEG-only behaviour. Without a motion sensor it falls back by itself. Details: [firmware/README.md](firmware/README.md).

## Evidence

All results come from **replaying public recordings through the detection code**, not from people wearing the cap.

| Dataset | Detector | Seizures found | False alarms |
|---|---|:---:|:---:|
| **CHB-MIT**, 23 subjects | Baseline-normalised EEG, held-out subjects | **52.1%** | 0.97 per **hour** |
| **SeizeIT2**, 125 patients | EEG + motion convulsive alarm (exploratory) | **38 of 52** | 0.51 per **day** |

<p align="center"><img src="paper/figures/seizeit2_results.png" alt="SeizeIT2 results: seizures detected by type, and detection against false alarms per day" width="850"></p>

- CHB-MIT has no FP1-FP2 channel, so it was *derived* from neighbouring channels.
- SeizeIT2 uses behind-the-ear EEG and a neck-worn motion sensor, not this cap. The 52 are focal-to-bilateral tonic-clonic seizures.
- The C++ detector on the ESP32 matches the Python evaluation on all 2,850 SeizeIT2 recordings.

Read more: [evaluation/](evaluation/) · [audit report](docs/audit_report.md) · [paper (PDF)](paper/iclt2026_epilepsy_alarm.pdf)

## Hardware

`Electrodes → EXG BioAmp Pill (nominal gain 1000) → LM358 buffer → 10 kΩ / 100 nF filter → ESP32 GPIO 34`

| GPIO | Use |
|---|---|
| 34 | EEG input |
| 35 | Battery voltage |
| 2 | Heartbeat LED |
| 18 | 500 ms trigger pulse on an alarm |
| 25 / 26 / 27 | Green / red / blue light |
| 21 / 22 | SDA / SCL for the MPU9250 (address 0x68) |

Full wiring: **[hardware/PIN_CONNECTIONS.md](hardware/PIN_CONNECTIONS.md)**

## Run it yourself

**1. Wire** the front end, and the MPU9250 if you use it. `firmware/mpu9250_bringup/` checks the motion wiring.

**2. Flash** with Arduino IDE 2.x and the `esp32` board package **2.0.x**. No extra libraries.

| Version | Sketch |
|---|---|
| EEG + motion | `firmware/eeg_motion/seizure_monitor_eeg_motion` |
| EEG only | `firmware/eeg_only/seizure_monitor_eeg` |

> [!WARNING]
> The Wi-Fi password in the code is `12345678`. Change it before real use.

**3. Power** from a USB battery bank once electrodes are on skin.

**4. Watch it** on a phone, a laptop, or both.

<details open>
<summary><b>📱 Phone app</b></summary>

1. Copy `app/vera_app.apk` to an Android phone and allow *Install unknown apps*.
2. Join the cap's Wi-Fi network, `Vera_EEG_Cap`. No internet is needed.
3. Open the app: live state, battery, seizure duration and waveform.

The buttons for each state let you demo the alert without electrodes. *(The file and network names come from the code and still use an older project name.)*

</details>

<details open>
<summary><b>💻 Python analyser</b></summary>

```bash
pip install pyserial numpy scipy matplotlib requests
python analyzer/seizure_monitor.py
```

Set `port` in the `Config` class first. You get an 11-panel dashboard with the raw signal, spectrum, marker trends and state. Changes are saved to
`seizure_session.jsonl`, and `Config.alert_webhook` can send push alerts through services such as ntfy.sh or Pushover.

</details>

<details>
<summary><b>🔌 REST API and serial format</b></summary>

The cap answers at `http://192.168.4.1`:

| Endpoint | Returns |
|---|---|
| `GET /status` | State, battery, seizure duration, thresholds and simulation flag; the motion firmware adds detector details |
| `GET /eeg` | Last 128 samples, about 640 ms |
| `GET /simulate?state=NORMAL\|BROWNOUT\|BLACKOUT\|POST-ICTAL` | Shows a state for demos; real detection keeps running |

**Serial, 115200 baud:** `eegValue baseline diff state adaptThreshold`, one line per sample. Lines starting with `#` are logs.

</details>

## Repository map

| Path | What is in it |
|---|---|
| `firmware/` | Both firmware versions, motion check, detector test and serial logger |
| `analyzer/` | Python analyser and dashboard |
| `app/` | Android app |
| `hardware/` | Wiring reference |
| `evaluation/` | Replay evaluation, stored results and audit scripts |
| `paper/` | LaTeX source, figures and PDF |
| `docs/` | Diagrams and audit report |

## What is and is not verified

| Piece | Status |
|---|---|
| Detection code | Replayed on CHB-MIT and SeizeIT2, results stored |
| Firmware | Both versions compile for ESP32 (Arduino-ESP32 2.0.17). **Not timed on the device** |
| Amplifier and filter | Nominal values, not measured on this build |
| Recordings from the cap | None included |
| Human testing | **None** |
| EEG coverage | One channel, so no second channel to confirm an event |
| Thresholds | Based on published work (Shoeb 2009, Gotman 1982, Subasi 2005), not a validated clinical classifier |
| App | Android only, sideloaded |

## Roadmap

- [ ] Bench tests of the amplifier and motion sensor
- [ ] Overnight recordings and an ethics-approved study
- [ ] More EEG channels, and Bluetooth streaming
- [ ] 50/60 Hz notch filter on the device
- [ ] EDF/BDF export, and push notifications in the app

## Tech stack

ESP32 · Arduino C++ · EXG BioAmp Pill · MPU9250 · Python · SciPy · Matplotlib · Flutter · LaTeX

## Licence

[MIT](LICENSE).
