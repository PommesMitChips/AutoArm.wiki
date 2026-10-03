Run these commands in the **AutoArm** programmable block. Add a named target when needed, for example `GoHome(Arm 2)` or `Speed(0.2,Arm 2)`.

Where a command lists options separated by `/`, choose one.

See [Using commands](https://github.com/PommesMitChips/AutoArm/wiki/Using-Commands) for argument formats and toolbar setup.

## Control and setup

| Command | Action |
| --- | --- |
| `On` | Load settings, discover the arm and enable control. |
| `Off` or `Stop` | Stop the target arm and cancel an active tool operation. |
| `Toggle` | Switch arm control on or off. |
| `Hold` | Capture and hold the current head pose; enable control if needed. |
| `Reload` | Apply Custom Data settings and leave the arm OFF. |
| `Rescan` | Rediscover the arm and leave it OFF. |
| `StopAll` | Stop every arm hosted by this AutoArm PB. |

## Arms and cockpits

| Command | Action |
| --- | --- |
| `Select Arm 1` | Select the arm and pair the sole occupied cockpit. |
| `Select(HRZ,Arm 1)` | Pair the cockpit and set the movement view to HEAD, HRZ or VRT. |
| `Release Arm 1` | Release that arm's cockpit pairing. |
| `Claim Arm 1` | Assign the arm to this AutoArm PB, transferring it from its previous PB if needed. Run `On` and pair a cockpit afterwards. |
| `Unclaim Arm 1` | Stop the arm and remove its assignment from this AutoArm PB. |

`Claim` and `Unclaim` use the space-separated forms shown above.

See [Multiple cockpits and players](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Cockpits-and-Players) and [Multiple programmable blocks](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Programmable-Blocks).

## Movement view and inputs

| Command | Action |
| --- | --- |
| `Mode HEAD` | Move relative to the head's orientation. |
| `Mode HRZ` | Move relative to the cockpit's forward, left and up axes. |
| `Mode VRT` | Use cockpit up/down for W/S and cockpit backward/forward for Space/C. A/D remains left/right. |
| `ReadKeyboard On/Off/Toggle` | Enable, disable or toggle movement-key input. |
| `ReadRoll On/Off/Toggle` | Enable, disable or toggle Q/E roll input. |
| `ReadMouse On/Off/Toggle` | Enable, disable or toggle mouse turning. |

`MovementMode` and `ControlMode` are aliases for `Mode`. For example, `MovementMode HRZ`.

## Aim and rotate

These commands require the arm to be ON.

| Command | Action |
| --- | --- |
| `Face Forward/Back/Left/Right/Up/Down` | Aim the head along the chosen direction. HEAD uses the base's axes; HRZ and VRT use the cockpit's axes. |
| `Forward`, `Back`, `Left`, `Right`, `Up`, `Down` | Short forms of the corresponding `Face` command. |
| `Step Yaw/Pitch/Roll [degrees]` | Rotate the target; omit degrees to use the configured step size. |
| `Yaw <degrees>` | Apply signed yaw, from −180 to +180 degrees. |
| `Pitch <degrees>` | Apply signed pitch, from −180 to +180 degrees. |
| `Roll <degrees>` | Apply signed roll, from −180 to +180 degrees. |
| `YawLeft` / `YawRight` | Apply positive / negative step-size yaw. |
| `PitchUp` / `PitchDown` | Apply positive / negative step-size pitch. |
| `RollLeft` / `RollRight` | Apply negative / positive step-size roll. |

Examples: `Face Up`, `Step Yaw 15`, `Roll(-30,Arm 2)`.

## Speed and tolerance

| Command | Range and units |
| --- | --- |
| `Speed <value>` | Head translation: 0–5 m/s. |
| `TurnSpeed <value>` | Head rotation: 0.01–30 degrees/s. |
| `StepSize <value>` | Rotation step: 0.01–180 degrees. Alias: `StepAngle`. |
| `JointSpeed <value>` | Rotor/hinge cap: 0.01–5 RPM. |
| `PistonSpeed <value>` | Piston cap: 0.01–2 m/s. |
| `HomeSpeed <RPM> <m/s>` | Home rotary cap: 0.01–5 RPM; piston cap: 0.01–2 m/s. |
| `OrientationTolerance <degrees>` | 0–30 degrees. Stops the arm; run `On` after changing it. |

For startup settings, edit [Custom Data](https://github.com/PommesMitChips/AutoArm/wiki/Configuration). The `Speed` command corresponds to the `HeadSpeed` configuration key; `TurnSpeed` corresponds to `HeadTurnSpeed`.

## Home

| Command | Action |
| --- | --- |
| `SetHome` | Save the current joint positions and leave the arm OFF. |
| `GoHome` | Return to saved Home and stop on completion. |
| `HomeInfo` | Show the saved Home information. |

`GoHome` can start while the arm is OFF. Cockpit input cancels the return.

See [Home and automatic movement](https://github.com/PommesMitChips/AutoArm/wiki/Home-and-Automatic-Movement).

## Positions and waypoints

These commands require the arm to be ON.

| Command | Action |
| --- | --- |
| `MoveTo <x> <y> <z>` | Set a base-relative position while holding orientation. |
| `OrientTo <fx> <fy> <fz> <ux> <uy> <uz>` | Set forward and up vectors while holding position. |
| `MoveToPosOri <x> <y> <z> <fx> <fy> <fz> <ux> <uy> <uz>` | Set both position and orientation in the base frame. |
| `Path <pose> \| <pose> ...` | Follow 1–32 world-space waypoints. Each pose has nine numbers: position, forward vector and up vector. |

Base-frame axes are x = forward, y = left, z = up. Forward and up vectors must be finite, nonzero and not parallel. `Path` requires `Speed` greater than zero and ready equipment.

## Tools

These commands are forwarded to the paired **ToolSwap** PB.

| Command | Action |
| --- | --- |
| `Tool <number>` or `Tool <exact name>` | Park the current tool if needed, then pick up the requested tool. Alias: `ToolSwap`. |
| `Park [number]` | Park and detach the mounted tool. Omit the number for automatic stand matching. |
| `ToolScan` | Scan and reconcile tool equipment. Leaves control OFF. |
| `ToolInfo` | Show discovered tools and the current operation. |
| `SwapCancel` | Cancel and stop the current tool operation. |

A successful pickup resumes arm control. Parking leaves the arm OFF; run `On` to control the bare arm. After cancelling, inspect the attachment state and use `ToolScan` if recovery is required, then `On`.

See [ToolSwap setup](https://github.com/PommesMitChips/AutoArm/wiki/ToolSwap-Setup).

## Reports

| Command | Action |
| --- | --- |
| `Info` | Show the detailed report. Aliases: `Help`, `Settings`. |
| `Status` | Resume the live status display. |
| `Check` | Check configuration and arm topology. |
| `Joints` | List detected joint groups and their translation/orientation weights. |
| `Bindings` | Show movement and toolbar controls. |
| `Version` | Show the script version. |

## Pivot measurements

| Command | Action |
| --- | --- |
| `PivotProbe` | Show the probe command help. |
| `PivotProbe Start <group>` | Capture a starting snapshot for a rotor/hinge group; use `Joints` to find its number. |
| `PivotProbe End` | Measure a manual trial and show the results. |
| `PivotProbe Report` | Show the recorded trials. |
| `PivotProbe Reset` | Clear the recorded trials. |

Between Start and End, manually move only the chosen group by 1–15 degrees, stop it and let it settle. The probe records measurements without changing pivot settings.
