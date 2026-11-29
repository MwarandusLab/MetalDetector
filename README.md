# Metal Detector (Arduino + GSM alert)

An Arduino **metal detector** that senses nearby metal and raises an alert, including an SMS notification via a GSM module.

---

## What it does

Reads a metal-detection sensor (inductive/coil) and, on detecting metal, triggers a local alarm and sends an SMS through the GSM module to a configured number.

## Tech stack

| | |
|---|---|
| MCU | Arduino |
| Sensing | Metal-detection sensor / coil |
| Alerting | GSM module (SMS) + local alarm |

## Project structure

```
MetalDetector.ino   Metal detect → alarm + GSM SMS alert
```

## Configuration

Set the destination phone number in the `AT+CMGS` command before uploading.

## Getting started

1. Open in Arduino IDE; wire the detector sensor and GSM module.
2. Insert a registered SIM, set the number, and upload.

---

© MwarandusLab. All rights reserved.
