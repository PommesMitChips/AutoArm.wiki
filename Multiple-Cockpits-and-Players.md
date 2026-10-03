Several players can control different arms simultaneously on the same construct. Pair each arm to a different cockpit or control seat using `Select` on the AutoArm PB.

A pairing belongs to the cockpit block. Anyone who takes control of that cockpit can operate its paired arm. Cockpit names do not need to match the arm names.

## Example: two arms and two players

Both players need access to their cockpit and the AutoArm PB's toolbar actions.

Use these blocks:

| Block | Name |
| --- | --- |
| First arm's base and head | `Arm 1 - Base`, `Arm 1 - Head` |
| Second arm's base and head | `Arm 2 - Base`, `Arm 2 - Head` |
| First player's cockpit | Any name, for example `Drill Seat` |
| Second player's cockpit | Any name, for example `Welder Seat` |
| AutoArm programmable block | Any name, for example `AutoArm PB` |

Enable both arms:

```text
On(Arm 1)
On(Arm 2)
```

### Pair the first cockpit

1. The first player enters `Drill Seat`.
2. Keep every other cockpit or controller on the construct unoccupied.
3. Run `Select(HRZ,Arm 1)` on the AutoArm PB.
4. Check that the PB reports Arm 1 paired to `Drill Seat`.
5. The first player exits the cockpit briefly.

### Pair the second cockpit

1. The second player enters `Welder Seat`.
2. With that as the only occupied controller, run `Select(HRZ,Arm 2)`.
3. Check that the PB reports Arm 2 paired to `Welder Seat`.
4. The first player returns to `Drill Seat`.

Both players can now use their cockpits at the same time. Each arm reads input from its paired cockpit.

Use `Select Arm 1` instead of `Select(HRZ,Arm 1)` to keep that arm's current movement view. HEAD, HRZ and VRT can be chosen independently for each arm.

## Toolbar buttons for each player

The PB has one selected default command target. The last `Select` above makes that Arm 2, while both cockpit pairings remain active.

Give toolbar actions an explicit target so one player's button does not act on the other player's arm:

| Drill Seat button | Welder Seat button |
| --- | --- |
| `On(Arm 1)` | `On(Arm 2)` |
| `Off(Arm 1)` | `Off(Arm 2)` |
| `GoHome(Arm 1)` | `GoHome(Arm 2)` |
| `Tool(1,Arm 1)` | `Tool(1,Arm 2)` |

## Change a pairing

To remove a pairing, run `Release Arm 1`. The arm stops reading that cockpit's input. An arm under manual control holds its pose; an existing Home or Path operation can continue.

To pair it to another cockpit, occupy only the new cockpit and run `Select Arm 1`. Pairing one cockpit to another arm transfers that cockpit's input to the new arm.

## After a restart

Pairings are saved. After reloading the script or restarting the world, run `On` for each arm you want to use.

## If Select fails

`Select` requires exactly one occupied controller on the construct when you issue it. If two players are seated during pairing, have one exit briefly and run the command again. Existing pairings remain active when a new pairing attempt fails.

The same pairing process works when the arms are hosted by [different AutoArm PBs](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Programmable-Blocks). Run each arm's commands on the PB that owns it.
