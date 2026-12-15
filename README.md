# Autonomous Line-Tracking & Obstacle-Recovery Mobile Robot

> **Interactive 3D Hardware Twin & Case Study:** **[mansoor-alam.vercel.app/work/autonomous-robot-control](https://mansoor-alam.vercel.app/work/autonomous-robot-control)** · **Physical Build Photo Dossier (`103 MB` PDF):** **[Releases (`v1.0.0`)](https://github.com/smasus/AUTONOMOUS-ROBOT/releases/tag/v1.0.0)**

Differential-drive autonomous robotics platform integrating an **Arduino Uno (`ATmega328P`)**, dual **`150 RPM` DC BO gearboxes** with rotary encoder discs, an **`L298N` dual H-bridge driver**, twin **`MH-B` IR reflectance sensors**, and a **single `SG90` pan-servo-swept `HC-SR04` ultrasonic scanner (`0°–180°`)** to execute closed-loop line tracking, obstacle bypass, and deterministic path re-acquisition.

![Circuit & Wiring Schematic](assets/Line_Follower_Circuit_Schematic.png)

---

## Hardware Architecture & Design Decisions

- **Power Bus Decoupling:** Separated motor drive power (`2S 18650 Li-ion`, `2600 mAh`) from controller logic rails to eliminate Arduino brownout resets during high-current differential pivot turns.
- **Single-Servo Panning Sonar (`0°–180°`):** Replaced multi-sensor fixed ultrasonic arrays with one `SG90`-actuated `HC-SR04` module, reducing front wiring harness bulk and quiescent current draw while sweeping left/center/right clearances.
- **Closed-Loop Track Logic:** State-machine controller switches between PID/differential IR reflectance tracking, ultrasonic stop-and-scan bypass maneuvers, and track-edge search recovery on the test oval.

---

## Repository Contents

| Artifact | Description |
| :--- | :--- |
| **`assets/Line_Follower_Circuit_Schematic.png`** | Complete Arduino Uno + L298N H-Bridge + Dual IR + Dual 18650 wiring schematic |
| **`CONTROL SYSTEMS case.pdf`** | Primary control-systems engineering report |
| **`CONTROL SYSTEMS- CASE STUDY 2.pdf`** | Closed-loop tuning & obstacle-recovery validation study |
| **`CONTROL SYSTEMS presentation.pptx`** | Hardware architecture & oval track validation deck |
| **Release [`v1.0.0`](https://github.com/smasus/AUTONOMOUS-ROBOT/releases/tag/v1.0.0)** | Multi-angle physical hardware photograph dossier (`AUTONOMOUS ROBOT.pdf`, `103.1 MB`) |
