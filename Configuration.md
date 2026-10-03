Edit the programmable block's **Custom Data** to set startup defaults. Keep its generated settings when changing individual values.

## Global and per-arm settings

AutoArm uses `[global]` for defaults and a section for each arm. A value in an arm section overrides the same value in `[global]`.

```ini
[global]
Format=7
HeadSpeed=0.2
HeadTurnSpeed=5
MovementMode=HEAD
ReadKeyboard=true
ReadRoll=true
ReadMouse=false

[Arm 1]
ToolSwapPB=

[Arm 2]
HeadSpeed=0.4
MovementMode=HRZ
ToolSwapPB=
```

Run `On` for each affected arm to apply its settings and enable it, or `Reload` to apply them while leaving it OFF.

## Common AutoArm settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `HeadSpeed` | `0.2` | Head translation speed in m/s. |
| `HeadTurnSpeed` | `5` | Head rotation speed in degrees/s. |
| `MovementMode` | `HEAD` | HEAD, HRZ or VRT movement view. |
| `ReadKeyboard` | `true` | Read movement keys. |
| `ReadRoll` | `true` | Read Q/E roll input. |
| `ReadMouse` | `false` | Read mouse turning input. |
| `MouseSensitivity` | `0.025` | Mouse turning sensitivity. |
| `StepAngle` | `5` | Default toolbar rotation increment in degrees. |
| `JointSpeed` | `0.5` | Rotor/hinge speed cap in RPM. |
| `PistonSpeed` | `0.2` | Piston speed cap in m/s. |
| `HomeJointSpeed` | `0.5` | Home rotor/hinge cap in RPM. |
| `HomePistonSpeed` | `0.2` | Home piston cap in m/s. |
| `OrientationTolerance` | `3` | Orientation tolerance in degrees. |
| `PositionDamping` | `0` | Position damping. |
| `OrientationDamping` | `0` | Orientation damping. |
| `ToolSwapPB` | Empty | Optional explicit ToolSwap PB name. |

Generated `Actuators` tables contain the translation and orientation weights for each joint stage. Keep them with their arm sections. Use `Joints` to inspect the detected groups.

## Common ToolSwap settings

ToolSwap uses `[global] Format=2`, with matching arm sections.

```ini
[global]
Format=2
Tools.Enabled=true
Tools.ApproachDistance=0.5
Tools.MoveSpeed=0.05
Tools.TurnSpeed=2

[Arm 1]
Link.ArmPB=AutoArm PB
```

`Tools.MoveSpeed` and `Tools.TurnSpeed` set docking and withdrawal speeds. AutoArm's head speeds apply to ordinary travel.

Use each PB's actual name for explicit pairing. See [ToolSwap setup](https://github.com/PommesMitChips/AutoArm/wiki/ToolSwap-Setup).

[Configuration examples](https://github.com/PommesMitChips/AutoArm/blob/main/docs/examples) · [AutoArm commands](https://github.com/PommesMitChips/AutoArm/wiki/AutoArm-Commands)
