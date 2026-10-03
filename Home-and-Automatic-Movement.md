Use Home for a repeatable joint pose, or issue position and waypoint commands for automatic movement.

## Save a Home position

1. Run `On(Arm 1)`.
2. Use the cockpit to move the arm to the position you want to save.
3. Release the movement controls.
4. Run `SetHome(Arm 1)`.

SetHome saves the actuator positions and leaves the arm OFF. Run `HomeInfo(Arm 1)` to inspect the saved pose.

## Return Home

```text
GoHome(Arm 1)
```

GoHome can start while the arm is OFF. It stops on completion. Cockpit input cancels the return.

To set the return speed caps:

```text
HomeSpeed(0.5,0.1,Arm 1)
```

The values are rotor/hinge RPM and piston metres per second.

## Move to a position

Run `On` first, then use base-relative coordinates:

```text
MoveTo(2,0,1,Arm 1)
```

This targets a point 2 metres forward, 0 metres left and 1 metre up from the base, while keeping the current orientation. Choose a reachable position for your arm.

| Axis | Base-relative direction |
| --- | --- |
| x | Forward |
| y | Left |
| z | Up |

`OrientTo` sets forward and up vectors in that same base frame. For example, `OrientTo(1,0,0,0,0,1,Arm 1)` aims forward with up along the base's up axis.

`MoveToPosOri` combines all nine values: position, forward vector and up vector.

## Follow waypoints

`Path` uses **world coordinates**. Each waypoint contains nine numbers:

```text
x y z forwardX forwardY forwardZ upX upY upZ
```

Separate waypoints with `|`, and add the arm name after a comma:

```text
Path <first nine values> | <next nine values>, Arm 1
```

Replace the placeholders with actual world-space positions and direction vectors. Supply 1–32 waypoints, keep `Speed` above zero and start with ready equipment. The arm follows them in order and holds the final pose. Cockpit input cancels the path.

## Keep another arm in use

Target commands explicitly, such as `GoHome(Arm 1)`, while another player operates Arm 2 from its paired cockpit. Use [separate cockpit pairings](https://github.com/PommesMitChips/AutoArm/wiki/Multiple-Cockpits-and-Players) so that input is routed to the intended arm.
