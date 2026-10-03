Run these commands in the **ToolSwap** programmable block. `Tool`, `Park`, `ToolScan`, `ToolInfo` and `SwapCancel` can also be run on the paired AutoArm PB.

Use a named target for several arms, for example `Tool(1,Arm 2)`.

## Tools

| Command | Action |
| --- | --- |
| `Tool <number>` | Pick up that tool, parking the mounted tool first if needed. |
| `Tool <exact name>` | Pick up a tool by its exact profile or marker name. Use its number if the name is ambiguous. |
| `ToolSwap <number or name>` | Alias for `Tool`. |
| `Park` | Park and detach the mounted tool using automatic stand matching. |
| `Park <number>` | Park at the configured `Arm 1 - ParkMerge N` port. |
| `ToolScan` | Scan and reconcile equipment. Leaves arm control OFF. |
| `SwapCancel` | Cancel and stop the current tool operation. |

Wait for a tool operation to finish before starting another. Pickup resumes arm control after readiness is confirmed. Parking leaves the arm OFF.

## Control and reports

| Command | Action |
| --- | --- |
| `On` | Load settings, scan equipment and request arm control when ready. |
| `Reload` | Apply Custom Data settings while OFF. |
| `Off` or `Stop` | Cancel and stop the equipment operation. |
| `ToolInfo` | Show the tool and operation report. Aliases: `Info`, `Status`. |
| `Version` | Show the ToolSwap version. |
| `Select Arm 2` | Choose this ToolSwap PB's default command target. |
| `StopAll` | Cancel operations for every arm hosted by this ToolSwap PB. |

`Select` on ToolSwap changes the command target. Pair cockpits using `Select` on the AutoArm PB.

After a cancelled operation, inspect the equipment and run `ToolScan` if recovery is required, then `On`.

[ToolSwap setup](https://github.com/PommesMitChips/AutoArm/wiki/ToolSwap-Setup) · [Multiple arms on one grid](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Arms-on-One-Grid) · [Using commands](https://github.com/PommesMitChips/AutoArm/wiki/Using-Commands)
