# Configuring a Drone — SPEEDYBEEF405AIO Flight Controller Project

## Overview
This repository documents my process of **configuring a quadcopter from scratch** using the SPEEDYBEEF405AIO flight controller (STM32F405) with Betaflight firmware.
It includes hardware setup, connection mapping, feature activation, PID tuning, and blackbox log interpretation. The aim was to learn how flight controller parameters
affect drone stability, responsiveness, and control accuracy through careful, safe, bench-level testing and simulation.

## Purpose
- Demonstrate understanding of drone electronics, firmware configuration, and PID tuning.
- Show the end-to-end process of configuring a drone to a working setup.
- Explore how sensor alignment, IMU filtering, and PID changes influence performance.
- Build a solid foundation for future drone automation and robotics integration.

## Repository Structure
- `BETA_CLI.txt` — Exported configuration file representing the achieved working setup.
- `README.md` — Overview of configuration process (this file).
- `CONFIG_EXPLAINER.txt` — Step-by-step explanation of configuration commands and their purpose.
- `HARDWARE.md` — Hardware list, wiring checklist, and bench test guide.
- `SUMMARY.txt` — Short summary describing this project.
- `DEMO/` — Future directory for screenshots or short demo clips of the configuration process.
- `BLACKBOX_LOGS/` — Contains sanitized analysis images and plots (no raw logs).

## Hardware Summary
- **Flight Controller:** SPEEDYBEEF405AIO (STM32F405)
- **ESCs:** DShot-capable ESCs
- **Motors:** 1960KV brushless motors (quad layout)
- **Receiver:** CRSF-compatible serial receiver
- **Battery:** 4S 1500mAh LiPo
- **Optional Modules:** GPS (u-blox), OSD telemetry

## Configuration Process Highlights
1. **Initial Setup:** Connected flight controller to Betaflight Configurator, verified motor and receiver mapping.
2. **Feature Enabling:** Activated telemetry, GPS, OSD, and airmode features.
3. **PID & Rate Tuning:** Adjusted PID profiles through bench simulations to achieve smooth response and minimal oscillation.
4. **Failsafe & AUX Mapping:** Configured safe disarm modes and channel assignments for flight modes.
5. **Blackbox Logging:** Used logs for data-driven tuning; analyzed vibration and gyro stability via sanitized plots.

## Learning Outcomes
- Gained hands-on experience configuring a flight controller using CLI and GUI tools.
- Understood the relation between PID parameters and drone responsiveness.
- Practiced blackbox log interpretation for tuning and troubleshooting.
- Strengthened foundation for future autonomous control or AI-assisted flight work.

## Safety Notice
All configuration and testing were done on the bench with propellers removed. No automated flight scripts or unsafe configurations are provided here.
Values in configuration files are illustrative and educational only.

---
**Author:** Om Prakash Sahu  
**GitHub:** [github.com/kanhaOmGM](https://github.com/kanhaOmGM)
