Use more than one AutoArm PB when you want separate controllers or need to spread larger arms across several programmable blocks.

Each arm must belong to exactly one AutoArm PB. Its name stays the same when you change its PB.

## Set up separate controllers

Name the programmable blocks, for example `AutoArm PB A` and `AutoArm PB B`.

Before loading the script, give each PB Custom Data containing only the arms it will own. Keep other settings if the PB is already configured.

**AutoArm PB A:**

```ini
[global]
Format=7

[Arm 1]
ToolSwapPB=
```

**AutoArm PB B:**

```ini
[global]
Format=7

[Arm 2]
ToolSwapPB=
```

Load the [AutoArm script](https://github.com/PommesMitChips/AutoArm/blob/main/stable/AutoArm_Compact.txt) into both PBs. Run `On(Arm 1)` on PB A and `On(Arm 2)` on PB B.

Pair each cockpit on its arm's PB using the [multiplayer pairing sequence](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Cockpits-and-Players).

## Move an existing arm to another PB

For a new receiving PB, set this Custom Data before loading AutoArm:

```ini
[global]
Format=7
```

Then:

1. Ensure the old and new PBs are functional and on the same construct.
2. On the **receiving** PB, run `Claim Arm 2`.
3. AutoArm stops the arm, removes its assignment from the old PB and copies its configuration to the receiving PB.
4. On the receiving PB, run `On(Arm 2)`.
5. With only the intended cockpit occupied, run `Select Arm 2` on the receiving PB.
6. Update that cockpit's toolbar buttons to run commands on the new PB.

Claiming an arm also updates its associated ToolSwap pairing. Check `HomeInfo(Arm 2)` and set Home again if the receiving PB has no saved Home for that arm.

`Unclaim Arm 2` on the current owner stops the arm and removes its assignment without assigning it elsewhere.

## Several arms per PB

Each PB can host up to eight named arm sections. Use one section per arm, and keep the arm names unique across AutoArm PBs on the construct.
