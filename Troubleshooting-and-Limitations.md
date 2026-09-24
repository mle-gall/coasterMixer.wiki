# Troubleshooting and Limitations

## The train does not move

- Enable the checkbox in the **Simulation** panel header.
- Read the **Startup Check** messages.
- Remember that every simulation begins at zero speed. The start location needs an active Transport, or a block graph that sets a positive transport target.
- A Friction Brake can slow or hold but cannot push. A Trim Brake can only cap speed.
- Verify that a captured block's graph reaches **Release Block**.
- Click **Recompute Simulation** after changing control or route setup.

## The route is wrong or ends early

- Inspect **Route Pieces** for the resolved order and forward/reversed labels.
- Check the connection on the end through which the train exits the current piece.
- For a switch, verify its active index and that the selected connection has a target.
- Choosing **Enter At: End** intentionally reverses the target piece.
- An unconnected end is a valid dead end; the simulation stops there.

## A zone or sensor appears in the wrong place

Positions are piece-local distances in meters, not normalized curve factors and not route-wide distances. Select the correct Curve object before editing its hardware. Use the overlays to check the authored span.

Only the first spline of a Curve object is currently evaluated.

## Followers flip on vertical track

Change **Orientation Frame** from **Z Up (Legacy)** to **Continuous Z Up** or **Minimum Twist**. If the flip occurs at the seam of a cyclic curve, also inspect **Bank Continuity** and the authored point tilts.

## Cars face the wrong direction or axes

- Choose the **Empty Axes** preset matching the imported rig’s forward/up convention.
- Use **Flip Train** for the whole rig or **Reverse Forward Axis** for one attached mount.
- If spacing looks correct along the route but couplers separate on tight curves, change **Car Mount Placement** to **Articulated**.
- Use **Car Mount Height** for a shared vertical correction instead of moving every payload.

## Wheel bones keep rotating or retain an angle

- Confirm the binding points to the intended armature and bone collection.
- Use one wheel bone per member of the selected collection and choose the correct local Euler axis.
- Use **Invert** for mirrored wheel sets.
- Changing/removing a managed binding removes its driver and restores its saved base rotation. If a bone still has a driver, verify that it is not an unrelated artist-authored driver, which Coaster Mixer deliberately preserves.
- Duplicate a working binding before selecting another bone collection; each duplicate receives independent ownership.

## Ride-camera framing is wrong

- Check the mounted empty and its facing/axis preset first.
- Adjust **Camera Offset** for the seat position and **Target Offset** for framing; **Look Ahead** controls route distance, not local Z height.
- Camera shake is deterministic. Disable it temporarily to inspect the authored framing, then tune Fine Vibration and Arm Motion separately.

## A block cannot stop or dispatch correctly

- Assign at least one suitable actuator to the block.
- Use a Transport or Friction Brake for exact stops; Trim Brakes cannot stop or hold.
- Keep hold positions inside the resolved block span and inside the assigned braking hardware.
- Make sure graph nodes form one connected sequence beginning at **Block Entered**.
- Control graphs with branches or cycles are not supported as general logic programs; heed graph warnings.
- End the intended sequence with **Release Block**.

## Driver triggers do not work

Use the registered driver function exactly as a driver expression:

```python
cm_trigger('your_channel')
```

Check that the sensor or block graph reaches its Trigger action, and that its spelling matches the driver. Trigger state is deterministic and repeats with the detected simulation cycle.

## Live playback differs after editing

The trajectory is cached from timeline time zero. Most relevant edits invalidate it automatically; **Recompute Simulation** explicitly rebuilds the preview when in doubt. Baked keys override live train-front motion until **Clear Baked Keys** is used.

## A cleared bake leaves the train stopped

Use **Clear Baked Keys** from the current version of Coaster Mixer. It removes the standalone curves, restores wheel drivers, re-enables simulation, and rebuilds the trajectory at the current frame. If the file was baked with an older alpha, update the add-on first, then clear the bake again.

## What works with the add-on disabled

A current standalone visual bake keeps train helpers, articulated mounts, wheel rotation, ride cameras, camera shake, and baked speed/G metrics running through native Blender animation. Live simulation, editing tools, overlays, and `cm_trigger()` driver calls still require the add-on.

If animation stops with the add-on disabled, confirm that **Bake Simulation** was run with alpha.9 or newer and that generated **CM Generated - … Bake** Actions exist.

## Generated helpers are hard to find

Look under **Coaster Mixer Generated → CM Generated - &lt;coaster&gt;**. Train helpers, cameras, and wheelcarriers have separate child collections. Generated bake Actions use the **CM Generated - … Bake** prefix. User-authored payload meshes and armatures are intentionally not moved into this hierarchy.

## Current limitations

- Blender 5.0 or newer is required.
- Only the first spline of each Curve object is used.
- The prototype currently models one root-driven train; multi-train block occupancy is not yet available.
- Switch topology is resolved from the current switch state. Animated switch keyframes are not sampled into the trajectory, so editing a switch rebuilds the preview from time zero with the newly selected route.
- The route walk is capped at 64 pieces as a safety limit.
- Trajectory discovery has a 20,000-frame safety limit before it falls back to available wrap/stop behavior.
- Data structures and Python APIs may change between releases.
- Standalone visual baking does not convert arbitrary `cm_trigger()` driver consumers; trigger markers are retained for manual/native animation workflows.

## Safe reset

**Reset & Utilities → Clear / Reset Curve Setup…** removes Coaster Mixer actuators, sensors, blocks, control graphs, and outgoing connections from the target curve. This is destructive to authored setup data, so save a backup or duplicate the curve first.

When reporting a bug, include the Blender version, exact reproduction steps, and a minimal `.blend` file when possible.


## Alpha Track Design

- Reload the add-on or restart Blender after installing an update; already loaded Python is not replaced automatically.
- The old Layout tab is retired. Use **N → Track**.
- For earlier noisy or densely keyed Force nodes, use **Recapture Incoming Forces**. It replaces current curve edits and supports Undo.
- Force capture uses spatial smoothing over approximately 2 m. Sub-span kinks may be softened in this provisional measurement.
- Force curves modify a local influence zone in layer order; final geometry may not exactly meet the edited targets.
- Automatic captured-F-curve reconciliation to connected speeds and verified ASTM class tables are not implemented.
- The operational route uses the first spline of each piece; separate additional design elements before connecting them.

See [Track Design](Track-Design) and [Connecting Design Figures](Connecting-Design-Figures).
