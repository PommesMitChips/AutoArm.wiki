Run commands in the programmable block's **Argument** field, or assign its **Run** action to a cockpit toolbar slot.

## Choose an arm

An untargeted command uses that programmable block's selected arm:

```text
On
Speed 0.2
```

Add the arm name as the final argument to target an arm directly:

```text
On(Arm 1)
On(Arm 2)
Speed(0.2,Arm 2)
MoveTo(2,0,1,Arm 2)
Tool(1,Arm 2)
```

A trailing comma also works:

```text
Speed 0.2, Arm 2
Tool 1, Arm 2
```

Command names ignore case. Arm and tool names must match their configured spelling and case. Use a decimal point in numbers, such as `0.2`.

## Pair a cockpit

Sit in the cockpit you want to use, with all other cockpits on the construct unoccupied, then run:

```text
Select Arm 1
```

To pair and set the movement view together:

```text
Select(HRZ,Arm 1)
```

`Select` both selects the default command target and pairs the occupied cockpit. Use an explicit arm argument on toolbar buttons when several players share a programmable block.

See [Multiple cockpits and players](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Cockpits-and-Players) for the pairing sequence.

## Add a toolbar button

1. Open your cockpit's toolbar configuration.
2. Choose the AutoArm programmable block.
3. Add its **Run** action.
4. Enter the command as the argument.

For example, use `GoHome(Arm 1)` for a Home button or `Tool(2,Arm 1)` for a welder pickup button.

Run AutoArm movement commands on the AutoArm PB. Tool commands can also be run directly on its paired ToolSwap PB.

## Run several commands

Separate commands with semicolons or newlines:

```text
On(Arm 1); On(Arm 2)
```

Each command is issued immediately. A batch does not wait for movement to finish. Use `Path` for a sequence of waypoints, and run each tool pickup or parking operation separately.

`StopAll` stops every arm hosted by the PB where it runs. It takes no arm argument.

[AutoArm commands](https://github.com/PommesMitChips/AutoArm/wiki/AutoArm-Commands) · [ToolSwap commands](https://github.com/PommesMitChips/AutoArm/wiki/ToolSwap-Commands)
