Build on a powered grid in a world with in-game scripts enabled.

## Build the arm

1. Place a rotor, hinge or piston as the first actuator.
2. Name it `Arm 1 - Base`.
3. Build the rest of the arm on its moving head. Intermediate joints can keep their ordinary names.
4. Name the tool or final terminal block `Arm 1 - Head`.
5. Place a cockpit or control seat on the same construct.
6. Place a programmable block on the same construct.
7. Paste the [AutoArm script](https://github.com/PommesMitChips/AutoArm/blob/main/stable/AutoArm_Compact.txt) into the programmable block's **Edit** window and save it.
8. Enter `On` in **Argument** and press **Run**.
9. Sit in your cockpit and move the arm.

Use the same arm name in both markers. For example, `Welder Arm - Base` goes with `Welder Arm - Head`.

Parallel hinges and pistons must line up and rejoin. A piston used as a brace to drive a hinged linkage is not supported.

## Controls

| Input | Action |
| --- | --- |
| W / S | Forward / backward |
| A / D | Left / right |
| Space / C | Up / down |
| Q / E | Roll the head |

Movement follows the head's orientation by default. Use `Mode HRZ` for cockpit-relative movement. Mouse turning is optional: run `ReadMouse On` to enable it.

Run `Off` to stop arm control and `On` to start again.

## Next steps

- [Illustrated Getting Started guide](https://github.com/PommesMitChips/AutoArm/blob/main/docs/GETTING_STARTED.md)
- [Multiple arms on one grid](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Arms-on-One-Grid)
- [Multiple cockpits and players](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Cockpits-and-Players)
- [ToolSwap setup](https://github.com/PommesMitChips/AutoArm/wiki/ToolSwap-Setup)
- [AutoArm commands](https://github.com/PommesMitChips/AutoArm/wiki/AutoArm-Commands)
