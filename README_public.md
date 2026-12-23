# Fanuc Robot Cell: Automated Pick and Place

Automated pick and place cell built around a Fanuc M-20iB/25 robot: programs, integration and documentation.

## Project Overview

This cell takes loose machined parts, finds them with a camera, picks them up and places them in set positions on pallets. Full pallets are loaded into baskets for washing, and the robot fetches the next empty pallet itself.

I wrote the robot programs and worked on the PLC, vision, operator screens and documentation that make the cell run as one system. I started the robot programs with positions still untaught. The cell was installed in October 2026 and is now running production, and I am still supporting it.

### How one cycle works

1. Parts exit the CNC machine onto a conveyor, which drops them into a bowl feeder.
2. A camera above the bowl finds a part that is clear of its neighbours and sends its position to the robot.
3. The robot picks the part. If the part needs turning, the robot sets it down in a hold station and grips it again at 90°.
4. The robot places the part in the next free position on the pallet.
5. When the pallet is full, the robot changes to its pallet tool and moves the pallet to the wash basket.
6. The robot collects an empty pallet and shows its printed tag to a second camera. A pallet that fails the check is discarded.
7. The robot changes back to the part tool and carries on.

## Hardware

| Item | Model | Used for |
|---|---|---|
| Robot | Fanuc M-20iB/25 | 6-axis arm, 25 kg payload, 1853 mm reach |
| Robot controller | Fanuc R-30iB Plus | Runs the robot programs |
| PLC | Allen-Bradley Compact GuardLogix 5380 (5069-L306ERS2) | Cell sequence and safety logic |
| Pallet camera | SICK InspectorP611 (V2D611P-MLSBI5) | Reads the tag on each pallet |
| Part feeder and camera | ARS FlexiBowl with FlexiVision | Presents and locates loose parts |
| Tooling | Automatic tool changer, 4 tools | 1 pallet gripper, 3 part grippers |
| Conveyor drives | 2 × Allen-Bradley PowerFlex 525 | Part infeed and basket conveyors |
| Operator station | Industrial touchscreen PC | Runs the operator screens (SCADA) |

**Software:** Studio 5000 (PLC), RoboDK and ROBOGUIDE (offline simulation), FlexiVision (part vision), EcoStruxure Machine SCADA Expert (operator screens).

**Communications:** EtherNet/IP between the robot and PLC, and TCP/IP to the part vision system.

## What I Did

### Robot programming
- Wrote the Fanuc TP programs for picking, placing, the hold station, pallet handling, tool changing, homing and recovery. There were 81 programs on file at the September 2026 code review, including set-up and test programs.
- Set up the user frames and tool frames, and re-taught them after the robot was moved.
- Added checks before and during each move: air pressure, correct tool fitted, tool locked and part gripped.
- Gave faults their own signals, so the PLC and operator can see what went wrong.

### PLC integration
- Mapped the signals between the robot and PLC, including program selection, start, hold and fault handling.
- Built a recipe structure so that a new part is added as a recipe, not as a change to the PLC logic.
- Added a heartbeat so the PLC can tell if the robot stops communicating. It is a monitoring signal, not a safety function.

### Vision
- Worked with the vision supplier to cut the camera-to-robot error from between 3 and 23 mm to about 0.8 mm.
- Added a timeout and retry limit to part location requests. The cell had once waited 40 minutes for a reply with no alarm. It now raises a fault in about 15 seconds, and this has since caught a real case of the vision system not replying.
- Wrote the procedure for teaching a new part, from camera training to pick, hold and place positions.

### Operator screens and tracking
- Developed screens for recipes, alarms, manual control and cell status, with user access levels.
- Added a changeover checklist for the operator to complete before production restarts.
- Built a log that records each part, the position it was placed in, and any faults.

### Documentation
- Control philosophy describing how the whole cell starts, runs, stops and recovers.
- Operator guide covering start-up, shut-down, faults and recovery.
- Register map, IO map, recovery guide and new-part teaching procedure.

## Program Structure

| Program | Description |
|---|---|
| `PICK_PLACE_CYCLE` | Main coordinator. Runs pick and place, with or without the hold station |
| `FULL_PALLET_CYCLE` | Full pallet swap: removes the full pallet and brings in an empty one |
| `PICK_OBJ` / `PLACE_OBJ` | Pick a part from the bowl and place it on the pallet |
| `HOLD_PLACE` / `HOLD_PICK_NINETY` | Set a part down in the hold station and re-grip it at 90° |
| `PICK_EMPTY_PALLET` / `PLACE_EMPTY_PALLET` | Collect an empty pallet and load it into position |
| `PICK_FULL_PALLET` / `PLACE_FULL_PALLET` | Move a full pallet to the wash basket |
| `CHECK_PALLET_TAG` | Shows the pallet to the camera to check its tag |
| `DISCARD` | Removes a pallet that fails the check |
| `SELECT_TOOL` | Master tool selector. Drops the current tool and collects the one needed |
| `GRIPPER_OPEN` / `GRIPPER_CLOSE` | Operate the gripper |
| `HOME` | Smart home routine that lifts only as high as the current zone needs |
| `RECOVERY` | Returns the robot to a safe position after a fault or power failure, using R[7] step tracking |
| `RESTART` | Works out where the cycle should resume after recovery |

## Register Map

The robot uses registers to remember what it is doing, even after a power loss.

| Purpose | Why it matters |
|---|---|
| Current step (R[7]) | Written before the move it covers, so the robot knows where it stopped |
| Active program | Stays set after a fault, so the PLC can see which program stopped |
| Current tool | Prevents the robot collecting a tool when it already holds one |
| Resume point | Tells the cycle where to continue after recovery |

## IO Map

| Signal group | Examples |
|---|---|
| PLC to robot | Start and hold, part located, pallet locked, air pressure healthy |
| Robot to PLC | Part picked, part placed, pallet picked, recovery in progress, individual faults |
| Robot tooling | Tool present, tool locked, part gripped, gripper open and close |

## Recovery System

This was the hardest part of the project. After a fault or power failure, the robot could be anywhere: above the bowl, inside a tool slot or holding a pallet. Going straight home could cause a collision.

1. **Track:** each work program saves its step number before it moves.
2. **Stop:** on a fault, the robot signals the cause to the PLC and pauses.
3. **Retreat:** `RECOVERY` reads the step number and picks the exit path for that location, such as backing out of a tool slot before lifting.
4. **Hold the cell:** the PLC keeps the rest of the cell waiting until the robot is home.
5. **Resume:** `RESTART` sets the resume point, so the cycle can continue without starting again.

## Status

| Area | Status |
|---|---|
| Tool management programs | Complete |
| Pick and place programs | Complete |
| Pallet handling programs | Complete |
| `GRIPPER_OPEN` / `GRIPPER_CLOSE` | Complete |
| `DISCARD` | Complete |
| IO and register mapping | Complete |
| Physical position teaching | Complete for current parts. New parts are taught as they are added |
| Recovery and restart system | In use. Code review fixes being checked against the robot |
| PLC and operator screens | In use. Improvements ongoing |
| Installation | Installed October 2026, running production. I am still providing support |

## What I Learned

- **Plan recovery from the start.** Knowing where the robot stopped is what makes a safe restart possible.
- **Put a time limit on every wait.** A cell that waits silently is harder to fix than one that raises a fault.
- **Trace the whole code path.** Reading the full sequence finds the cause, where a quick fix often hides it.
- **Track what is loaded on the robot.** The repository only helps if it matches the controller.

---

Program code, the full register and IO maps, and the recovery guide are kept in a private repository.
