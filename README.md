# 🤖 4-Joint Robotic Arm

University engineering project: a four-joint robotic arm driven by stepper
motors with encoder feedback and PID position control.

## ⚙️ Hardware

| Part | Role |
|---|---|
| **ESP32** | Main controller |
| **Stepper motors ×4** | One per joint |
| **DRV8825 drivers** | Step/direction drive, up to 1/32 microstepping |
| **600 P/R encoders ×4** | Quadrature position feedback (2,400 counts/rev) |

## 🎛️ Control

- Closed-loop PID per joint (P/I/D with anti-windup), output as step rate
- Homing routine against limit switches to zero the incremental encoders
- Acceleration ramps for smooth, stall-free motion

## 📄 Documents

- `robotic-arm-report.pdf` — full project report
- `robotic-arm-report.pptx` — presentation slides

*Firmware source will be added as the control code is finalized on hardware.*
