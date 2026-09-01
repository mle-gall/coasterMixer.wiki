# Train Rigging and Cameras

This page covers the current train workflow in the **Train** tab: physical properties, generated car mounts, imported rigs, articulation, wheel helpers, wheel spin, and ride cameras.

## Physical model

The root coaster stores the values used by the simulation:

- **Train Length** determines how much of the train overlaps hardware and block influence.
- **Train Weight** feeds gravity and force calculations.
- **Rolling Resistance** includes curvature-loaded wheel force as well as ordinary rolling loss.
- **Drag Coefficient** and **Frontal Area** produce aerodynamic drag proportional to speed squared.

When creating or editing mounts, Coaster Mixer can update **Train Length** to match the mount layout and resize a station that ends at the route seam. The station exit remains at route zero while its entry moves backward. Resizing is limited by the final track piece.

## Main train anchors

The train front is a dedicated empty at offset `0.00 m`. Trailing car mounts store their distance behind that front. The **Car Mounts** section lists every mount, its role, and its gap from the preceding anchor.

Available workflows:

- **Create Cars** creates a front anchor and a requested number of generated mounts.
- **Add Car** appends mounts to an existing train.
- **Attach Selected Empties** turns selected empties into route-driven mounts. The dialog can face them backward and optionally update train/station length.
- Click a mount’s displayed length to edit its gap. Later mounts shift with it so the train remains contiguous.
- **Remove** deletes a generated mount and its managed helper hierarchy.

Parent each car body or imported car root to its corresponding main mount. User-authored payload objects remain regular Blender objects.

## Placement modes and axes

**Car Mount Placement** controls how trailing anchors are solved:

- **Route Offset** places every mount at its authored meter offset along the route.
- **Articulated** preserves the requested coupler distance in world space, which gives a more convincing result for long cars and sharp curvature.

Use **Empty Axes** to match an imported asset’s forward/up convention. **Flip Train** reverses the whole train’s facing, while an individual mount can also use **Reverse Forward Axis**. **Car Mount Height** adds a shared vertical offset without changing every payload.

## IK-chain trains

**Attach IK Chain Train** binds a selected hierarchy as one lead controller plus trailing IK targets. Coaster Mixer records roles on the generated/attached empties so the lead follows the route and the targets maintain the imported chain’s intended spacing.

Choose the axis preset and **Flip Train** state during attachment. As with standard mounts, the operation can update physical train length and resize the seam station.

## Wheelcarrier helpers

Wheelcarrier helpers are optional symmetric attachment points derived from every main train anchor. Enable the section and configure:

- **Wheelcarrier Lateral** — left/right distance from the mount center;
- **Wheelcarrier Longitudinal** — fore/aft local offset;
- **Wheelcarrier Vertical** — additional local height.

**Create / Refresh Pairs** creates or updates left/right helpers. Disabling removes unused helpers. If other objects are parented to them, Coaster Mixer asks before detaching the helpers from management so payload objects are not deleted unexpectedly.

## Wheel-spin bindings

A wheel-spin binding converts cumulative train travel into native Euler rotation for all pose bones in one armature bone collection:

1. Click **+** under **Wheel Spin Drivers**.
2. Choose the wheel armature.
3. Choose a bone collection containing one pose bone per wheel.
4. Enter the physical wheel diameter.
5. Select the local X, Y, or Z rotation axis.
6. Enable **Invert** when the wheel set must turn in the opposite direction.

Use the duplicate button to reuse armature, diameter, axis, and inversion settings, then select a different bone collection. This is useful for left/right or road/up-stop wheel sets.

Managed drivers never overwrite an unrelated artist driver on the selected channel. Changing or removing a binding cleans its managed driver and restores the bone’s authored base rotation. Older bindings without stored base data return to zero.

## Ride cameras

**Create Ride Camera** adds a camera parented to a main train anchor and a route-driven look-ahead helper. Configure:

- mounted anchor;
- local XYZ seat offset;
- lens;
- look-ahead route distance;
- local XYZ target offset.

The target inherits the selected mount’s facing and bank conventions. Camera orientation is solved from the target direction and the mounted car’s banked up vector, avoiding the roll instability of a plain Follow Path/Track To setup.

### Camera shake

Shake is deterministic: the same frame always produces the same result, including while scrubbing or baking. Controls appear only when **Camera Shake** is enabled.

- **Master Amount** scales the combined effect.
- **Fine Vibration** uses train travel and speed for high-frequency movement.
- **Arm Motion** responds more slowly to lateral, vertical, and longitudinal load, with an adjustable response time.

Shake affects camera position, aim, and roll while preserving the authored seat and target offsets. Delete a ride camera with the **X** in its header; its managed target is removed while the mounted car remains untouched.

## Generated hierarchy

Coaster Mixer–owned objects are kept in the Outliner under:

```text
Coaster Mixer Generated
└── CM Generated - <coaster>
    ├── Train Rig
    ├── Cameras
    └── Wheelcarriers
```

This hierarchy contains generated helpers and cameras only. User-authored armatures, meshes, and payloads stay in their original collections.
