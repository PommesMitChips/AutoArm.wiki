One AutoArm programmable block can control up to eight named arms on the same construct.

## Name each arm

| Arm | First actuator | Tool or final block |
| --- | --- | --- |
| Arm 1 | `Arm 1 - Base` | `Arm 1 - Head` |
| Arm 2 | `Arm 2 - Base` | `Arm 2 - Head` |

Build and name all arms before loading AutoArm into a fresh programmable block. It creates a Custom Data section for each discovered arm.

For an existing installation, add a section for the new arm while keeping your existing settings:

```ini
[Arm 2]
ToolSwapPB=
```

## Enable the arms

Run these arguments on the AutoArm PB:

```text
On(Arm 1)
On(Arm 2)
```

Each arm has its own ON/OFF state, target pose and saved Home. `Off(Arm 1)` stops Arm 1 while Arm 2 continues. `StopAll` stops every arm hosted by that PB.

## Use one cockpit

Sit in the cockpit and run:

```text
Select Arm 1
```

To switch to the other arm, run `Select Arm 2` while that cockpit is the only occupied controller. The cockpit then controls Arm 2; Arm 1 loses cockpit input. Automatic movement already running on Arm 1 can continue.

Use named arguments for buttons that should always affect the same arm, such as `GoHome(Arm 1)`.

## Give arms different settings

Values in `[global]` apply to every arm. Values inside an arm's section override them:

```ini
[global]
Format=7
HeadSpeed=0.2
HeadTurnSpeed=5
MovementMode=HEAD

[Arm 1]
ToolSwapPB=

[Arm 2]
HeadSpeed=0.4
ToolSwapPB=
```

Run `On(Arm 1)` and `On(Arm 2)` after editing the settings. Keep generated actuator tables and any settings you still use when adding a new section.

## Several players

Pair each cockpit separately, then both players can operate their arms together. Follow [Multiple cockpits and players](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Cockpits-and-Players).

If the PB reports an instruction-budget limit, split the arms between [multiple programmable blocks](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Programmable-Blocks).
