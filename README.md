# Fanuc Robot Cell — Automated Pick and Place

## Overview

Designed and programmed an automated pick and place robot cell from scratch using a Fanuc M-20iB/25 industrial robot arm. The cell handles part picking, pallet management, tool changing and full power-failure recovery — all integrated with a Rockwell PLC over EtherNet/IP.

This is an active project currently in the build and commissioning phase.

---

## What I Built

### Robot Programming
Wrote 24+ Fanuc TP programs covering the full cell operation:

- **Pick and place** — vision-guided part picking, hold station re-orientation, PLC-guided placing
- **Pallet handling** — full pallet swap cycle including empty pallet placement with camera verification and auto-rotation retry
- **Tool management** — automatic tool changer with 4 tools, selection routing and safe slot approach logic
- **Recovery system** — power failure recovery that reads robot state at the point of fault and autonomously returns the robot to a safe position, then signals the PLC which program needs rerunning
- **Smart home routine** — zone-based Z clearance calculation to avoid collisions when returning to home from any position

### System Integration
- Mapped full DI/DO signal interface between robot and PLC
- Designed R register architecture for state tracking, fault diagnosis and PLC communication
- Integrated SICK camera for pallet orientation detection with automatic 180° correction retry
- Built step counter system (R[7]) so the recovery program always knows exactly where the robot was when power was lost

### Recovery Architecture
One of the more complex parts of the project. Every motion program writes its current step to a register before each move. On power restore, the recovery program reads that register and knows exactly which motion was in progress — down to whether the robot was approaching, inside, or retracting from a danger zone. It then takes the correct safe exit path and hands back to the PLC automatically with no operator intervention required.

---

## Technologies

| Technology | Used For |
|------------|----------|
| Fanuc TP | Robot programming |
| Fanuc R-30iB Controller | Robot controller |
| Fanuc M-20iB/25 | 6-axis robot arm |
| Rockwell Studio 5000 | PLC programming |
| EtherNet/IP | Robot-PLC communication |
| SICK Camera | Pallet orientation detection |
| RoboDK | Offline simulation and position verification |

---

## Skills Demonstrated

- Industrial robot programming (Fanuc TP)
- PLC integration and IO mapping
- Fault recovery system design
- State machine architecture
- Tool changer programming
- Vision system integration
- Technical documentation

---

## Project Status

| Area | Status |
|------|--------|
| Tool management programs | Complete |
| Pick and place programs | Complete |
| Pallet handling programs | Complete |
| Recovery and restart system | Complete |
| IO and register mapping | Complete |
| Gripper programs | In progress |
| Physical position teaching | Pending commissioning |
| PLC ladder logic | In progress |

---

> Full program code and technical documentation are held in a private repository.
