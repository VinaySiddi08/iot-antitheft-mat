# IoT Anti-Theft Flooring Mat

A Raspberry Pi-based intrusion detection system that combines pressure sensing, image capture, and remote alerting into a low-cost home security prototype.

## Problem

Traditional home security systems are expensive, require professional installation, and often rely on motion sensors that produce false positives from pets or environmental movement. This project explores whether a **floor-based pressure trigger** combined with **image confirmation** can produce a more reliable, lower-cost alternative.

## How it works

1. **Pressure detection** — Piezoelectric sensors embedded in a floor mat detect footsteps and weight changes.
2. **Image capture** — When pressure exceeds a threshold, the Pi camera captures a photo of the area.
3. **Local processing** — The Raspberry Pi processes the trigger and image locally, avoiding constant cloud uploads.
4. **Remote alert** — A GSM module sends an SMS alert to the homeowner, while the Wi-Fi module pushes the image to a connected dashboard for visual confirmation.

## Hardware

- Raspberry Pi 4 Model B
- Piezo pressure sensors (×4, embedded in mat corners)
- Pi Camera Module v2
- SIM800L GSM module
- Built-in Wi-Fi for cloud connectivity
- 5V power supply with battery backup

## Software stack

- **Python 3** on Raspberry Pi OS
- **GPIO** for sensor interfacing
- **picamera** for image capture
- **serial** library for GSM module communication
- **MQTT** for lightweight cloud messaging

## What I learned

- **Sensor calibration matters more than sensor quality.** Piezo sensors are noisy by default; most of the engineering effort went into thresholding and debouncing.
- **Edge processing reduces both latency and cloud cost.** Doing the trigger logic on the Pi meant only meaningful events traveled over the network.
- **GSM modules are surprisingly hard.** Power supply stability and AT-command sequencing caused most of the early failures.

## Status

Working prototype demonstrated as part of undergraduate capstone work. Not productionized.

---

**Author:** Vinay Siddi
**Contact:** vsiddi@albany.edu
