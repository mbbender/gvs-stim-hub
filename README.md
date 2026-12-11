# GVS Stim Hub

KiCad source for the v0.1 hub. The board combines an onboard IMU and a receiver for wearable ESP-NOW motion sensors with a galvanic vestibular stimulation circuit.

Open `stim-hub.kicad_pro` in KiCad. The project includes the PCB layout and all six schematic sheets.

## Prototype status

This research prototype has yet to be validated on the bench. Circuit review found that the stimulation output can deliver current at a zero-current command and flagged stability risks in the boost converter and reference buffer. Use the design for bench evaluation only.
