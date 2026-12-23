# Fanuc Robot Cell: Automated Pick and Place

An automated pick and place cell built around a Fanuc M-20iB/25 robot. It takes loose parts from a CNC machine, finds them with a camera and loads them onto pallets for washing.

**My role:** robot programming, PLC and vision integration, operator screens, commissioning and support.  
**Status:** installed in October 2026 and running production. I am still supporting it.

## Project Overview

### How one cycle works

1. Parts exit the CNC machine onto a conveyor, which drops them into a bowl feeder.
2. A camera above the bowl finds a part that is clear of its neighbours and sends its position to the robot.
3. The robot picks the part. If the part needs turning, the robot sets it down in a hold station and grips it again at 90°.
4. The robot places the part in the next free position on the pallet.
5. When the pallet is full, the robot changes to its pallet tool and moves the pallet to the wash basket.
6. The robot collects an empty pallet and shows its printed tag to a second camera. A pallet that fails the check is discarded.
7. The robot changes back to the part tool and carries on.

### Timeline

| When (2026) | What happened |
|---|---|
| March | Completed Fanuc teach pendant programming training |
| April to May | First robot programs, IO lists, register map, recipe structure and recovery design |
| June | Programs tested in simulation. Bowl feeder and vision system installed. Robot and PLC signals connected |
| July to August | Camera calibration, vision fault-finding, operator screens and recipe library |
| September | Full review of the robot programs, and rework of recovery and restart |
| October | Robot moved and frames re-taught, cell installed, operator guide and control philosophy written |
| November to December | Production support: fault handling, part tracking, new-part teaching and improvements |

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

**Software:** Studio 5000 (PLC), RoboDK v6.0.3 and ROBOGUIDE (offline simulation), FlexiVision (part vision), EcoStruxure Machine SCADA Expert (operator screens), FactoryTalk Linx Gateway (links the screens to the PLC).

**Communications:** EtherNet/IP between the robot and PLC, TCP/IP to the part vision system, and OPC between the operator screens and PLC.

## What I Did

### Robot programming
- Wrote the Fanuc TP programs for picking, placing, the hold station, pallet handling, tool changing, homing and recovery. There were 81 programs on file at the September code review, including set-up and test programs.
- Set up the user frames, tool frames and tool safety zones, and re-taught the user frames after the robot was moved.
- Added checks for air pressure, correct tool, tool lock and part grip.
- Used sensors to stop the robot part-way through a move when it reaches a pallet.

### PLC integration
- Mapped the signals between the robot and PLC, including program selection, start, hold and fault handling.
- Built a recipe structure for more than 140 products, so a new part is added as a recipe and not as a change to the PLC logic.
- Wrote the sequence that moves full baskets out and brings empty ones in.
- Added heartbeats so the PLC can tell if the robot or operator screens stop communicating. These are for monitoring and are not safety functions.

### Vision
- Installed and connected the bowl feeder and its camera system, and calibrated the camera to the robot.
- Set up checks that reject a part when another one is too close for the gripper.
- Wrote the procedure for teaching a new part, from camera training to pick, hold and place positions.

### Operator screens and tracking
- Built the operator screens, including home, recipes, alarms, manual control and cell status, with user access levels.
- Added recipe checks that stop an operator saving invalid values, and a changeover checklist to complete before production restarts.
- Locked robot program selection while the robot is running or recovering.
- Added fault pop-ups that tell the operator what to do.
- Built a log that records each part, where it was placed and any faults.

### Documentation
- Control philosophy describing how the whole cell starts, runs, stops and recovers.
- Operator guide with a training sign-off sheet.
- Register map, IO map, recovery guide and new-part teaching procedure.

## Problems I Solved

| Problem | Cause | Fix and result |
|---|---|---|
| Camera positions were 3 to 23 mm away from where the robot found the part | The robot and camera were not using matching reference frames | Checked the calibration grid with a caliper, then redid the frame and calibration. The error dropped to about 0.8 mm |
| The cell stopped for 40 minutes with no alarm | The PLC waited for a vision reply with no time limit | Added a resend and a retry limit. It now raises a fault in about 15 seconds, and has since caught a real case |
| The vision system failed to connect at start-up | The robot gave up after 5 seconds, but the connection program needs 8 seconds to start | Raised the limit to 10 seconds, and confirmed the fix with the supplier |
| The vision system kept using the old recipe | The recipe was only read when the connection opened | Traced the full program path to find it, and worked through the fix with the supplier |
| The operator screens could not read all the PLC signals | Reading each signal separately exceeded the driver and licence limits | Grouped the signals into larger values and split them on the screen side. No bigger licence was needed |
| Production paused when no recipe had changed | A background script was treating other events as a recipe change | Removed that check, so only a recipe download triggers the recipe pause |

Working on site also meant solving practical problems with the wider team, such as oil collecting in the hold station, coolant and swarf on the conveyor, and gripper changes.

## Program Structure

| Program | Description |
|---|---|
| `FRESH_START` | Prepares the cell, including loading an empty pallet if there isn't one |
| `PICK_PLACE_CYCLE` | Main coordinator. Runs pick and place, with or without the hold station |
| `FULL_PALLET_CYCLE` | Full pallet swap: removes the full pallet and brings in an empty one |
| `FULL_END` | Moves the last pallet to the basket at the end of a run |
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
| Installation | Installed October 2026, running production, with ongoing support |

## What I Learned

- **Plan recovery from the start.** Knowing where the robot stopped is what makes a safe restart possible.
- **Put a time limit on every wait.** A cell that waits silently is harder to fix than one that raises a fault.
- **Trace the whole code path.** Reading the full sequence finds the cause, where a quick fix often hides it.
- **Keep documents in step with the code.** I redesigned recovery and left the IO sheet describing the old version. I now aim to update documents within a week of a change.
- **Track what is loaded on the robot.** Next time I would review every change before merging it, and tag the version on the controller.

## Skills Used

Fanuc TP programming · Allen-Bradley PLC programming (ladder and structured text) · EtherNet/IP and TCP/IP · machine vision calibration · SCADA and operator screen design · VBScript · offline robot simulation · fault finding and commissioning · technical writing · Git

---

Program code, the full register and IO maps, and the recovery guide are kept in a private repository.
