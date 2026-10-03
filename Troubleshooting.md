Check the programmable block's status text first, then use the matching fix below.

## Arm not found or missing Head

Use the same prefix on the base and head: `Arm 1 - Base` and `Arm 1 - Head`. A fixed tool needs one head marker. ToolSwap tools use numbered markers such as `Arm 1 - Head 1 - Drill`.

Run `Check`, correct the reported names or connections, then run `On`.

## No cockpit input

1. Check that the arm is ON.
2. Occupy the intended cockpit.
3. Keep other controllers unoccupied while pairing.
4. Run `Select Arm 1` on the AutoArm PB.

Check `ReadKeyboard`, `ReadRoll` and `ReadMouse` if only some controls work. Mouse input is disabled by default.

## More than one cockpit is occupied

Have other players leave their cockpits briefly, then run `Select` again. They can return after pairing. Follow [Multiple cockpits and players](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Cockpits-and-Players).

## A toolbar button operates the wrong arm

Use an explicit target: `On(Arm 1)`, `GoHome(Arm 1)` or `Tool(1,Arm 1)`. An argument without an arm name uses the PB's selected command target.

## Arm already assigned to another PB

Give each arm to exactly one AutoArm PB. To transfer it, run `Claim Arm 1` on the receiving PB. See [Multiple programmable blocks](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Programmable-Blocks).

## ToolSwap partner not found or ambiguous

Both PBs must be on the same construct and contain the same arm section. Set `ToolSwapPB` in AutoArm and `Link.ArmPB` in ToolSwap to the actual partner names if automatic discovery is ambiguous.

## Tool will not attach

Start with the tool parked on connected merges. Its numbered head marker, rotor base and tool-side merge belong on the same rigid tool assembly. Keep one compatible loose rotor head on the arm and clear its attachment face. Use unlimited rotor angle limits for first pickup.

Run `ToolInfo` to check the discovered equipment. Correct the build, then run `ToolScan` and `On`.

## Tool change cancels while a player is seated

Release movement keys, roll and mouse turning until the operation finishes. Active input from the arm's paired cockpit cancels an automatic tool change.

## Wrong Custom Data format

AutoArm needs `Format=7` in `[global]`; ToolSwap needs `Format=2`. Save your preferred values, clear incompatible PB Custom Data and let the script generate fresh settings before restoring your preferences.

## Structure mismatch

Check that parallel stages line up and rejoin. If using shared `Structure` or `Actuators` settings, give a different arm its own matching settings.

## Motion is slow, unstable or stops

Inspect the PB's reported fault. Check speed, acceleration and damping values in [Configuration](https://github.com/PommesMitChips/AutoArm/wiki/Configuration), resolve the fault, then run `On`.

If several large arms reach the PB's instruction-budget limit, distribute them across [multiple PBs](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Programmable-Blocks).
