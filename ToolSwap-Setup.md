ToolSwap parks detachable tools on merge-block stands and uses a rotor coupler to attach them to the arm.

## Build the coupler and stands

1. Put a compatible loose **rotor head** at the end of the arm. Keep its attachment face clear.
2. Put a matching **rotor base** on each detachable tool.
3. Put a tool-side merge block beneath the tool housing.
4. Put a stand-side merge block directly below it, attached to the stand.
5. Park each tool with the two merges connected and the rotor base detached.
6. Orient the tool's working end so the arm can withdraw after detaching the tool.

For a drill stand, the arrangement is:

```text
drill head    drill base    rotor base
air           tool merge    air
air           stand merge   air
```

Use the same arrangement for a welder. Keep the rotor head on the arm and the rotor bases on the tools.

## Name the tools

Give each tool one reference block:

| Tool | Reference name | Optional rotor-base name |
| --- | --- | --- |
| Drill | `Arm 1 - Head 1 - Drill` | `Arm 1 - Mount 1` |
| Welder | `Arm 1 - Head 2 - Welder` | `Arm 1 - Mount 2` |

The reference can be the drill or welder itself. AutoArm uses that block as the tool head. Mount names help identify blocks in the terminal; ToolSwap normally discovers the rotor bases and merges automatically.

## Install ToolSwap

1. Place a second programmable block on the same construct.
2. Load the [ToolSwap script](https://github.com/PommesMitChips/AutoArm/blob/main/stable/AutoArm_ToolSwap_Compact.txt).
3. Run `On` and let the equipment scan finish.
4. Run `ToolInfo` to check the discovered tools.

Each tool rotor needs unlimited angle limits for its first pickup.

## Pair the programmable blocks

AutoArm and ToolSwap normally find their partner when both contain the same arm section. If there are several possible partners, use the actual PB names to pair them explicitly.

In the AutoArm PB's existing Custom Data:

```ini
[Arm 1]
ToolSwapPB=ToolSwap PB
```

In the ToolSwap PB's existing Custom Data:

```ini
[Arm 1]
Link.ArmPB=AutoArm PB
```

Keep `[global] Format=7` in AutoArm and `[global] Format=2` in ToolSwap. Merge these settings into the generated data, then run `On(Arm 1)`.

## Pick up and park

Run these on AutoArm:

```text
Tool(1,Arm 1)
Tool(2,Arm 1)
Park(Arm 1)
```

Run one operation at a time. After pickup completes, the arm resumes control. Parking leaves it OFF; run `On(Arm 1)` to control the bare arm again.

During a tool change, keep the arm's movement, roll and mouse inputs neutral. Active cockpit input cancels the automatic operation.

If an operation stops, use `ToolInfo` to inspect the state. `SwapCancel` cancels an operation; `ToolScan` reconciles equipment before you run `On` again.

## Tools for several arms

Use each arm's own prefix and tool numbers: `Arm 2 - Head 1 - Drill`, for example. A ToolSwap PB can have several arm sections and pair them with the same or different AutoArm PBs. Set `Link.ArmPB` inside each arm section if they use different controllers.

[ToolSwap commands](https://github.com/PommesMitChips/AutoArm/wiki/ToolSwap-Commands) · [Multiple cockpits and players](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Cockpits-and-Players)
