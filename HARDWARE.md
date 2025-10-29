# HARDWARE.md — Drone Build and Configuration Checklist

## Bill of Materials
- Flight Controller: SPEEDYBEEF405AIO (STM32F405)
- ESCs: DShot-compatible ESCs (x4)
- Motors: 1960KV brushless motors (x4)
- Propellers: 5-inch tri-blades (x2 pairs)
- Receiver: CRSF-compatible serial receiver
- GPS Module: u-blox (optional)
- Battery: 4S 1500mAh LiPo
- Frame: 220mm carbon fiber quad frame
- Power: PDB or direct-soldered harness
- Tools: Soldering station, multimeter, USB-to-UART cable

## Wiring Checklist
1. Verify continuity and polarity before powering components.
2. Solder ESC signal and power lines to FC pads per layout diagram.
3. Connect receiver via UART configured for CRSF.
4. Connect GPS and telemetry to separate UART ports.
5. Power FC via USB first, confirm detection in Betaflight.
6. With props removed, verify motor spin direction and ordering.
7. Calibrate accelerometer and check board alignment.
8. Configure modes and verify switch mapping.
9. Perform safe arming and disarming tests on bench.

## Bench Tests
- Verify IMU readings are stable.
- Test blackbox logging and OSD display.
- Ensure no overheating during idle motor spin.
- Validate failsafe triggers motor shutdown safely.

## Safety
Always remove propellers during configuration and motor tests.
Perform tests in a clear, supervised space and comply with local UAV safety laws.
