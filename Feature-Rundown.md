# Feature Rundown

## Alpha track design

The **Track** sidebar supports authoring coaster tracks section by section,
optional disconnected figures, and direct editing of resulting track geometry, Location/
Bearing/Bank/Radius/Force nodes, influence layers, Bézier force and roll editors,
provisional entry speeds, wireframe tube guides, and explicit station attachment.
Its dependency browser updates as nodes and influence zones move. Overlapping
viewport labels stack.
See [Track Design](Track-Design) for the workflow and current limitations.

## Curve-based track graph

Every Blender Curve object can be a track piece. A piece can connect from either its start or end to either end of another piece. Entering a target at its end traverses that piece in reverse, including its forward direction and bank sign.

More than one connection on an end creates a switch. The **Start Switch Position** or **End Switch Position** chooses the active exit. Coaster Mixer resolves the route from the root through the current switch choices. A route can be a closed circuit or an open, dead-end route for storage and transfer tracks.

The **Route Pieces** panel shows the resolved order, direction, and length of every piece.

## Arc-length placement and banking

Followers are positioned by distance along the resolved route, rather than by a curve's parametric factor. This keeps apparent train speed consistent through unevenly spaced curve control points.

Curve tilt supplies banking. Each piece offers three orientation modes:

- **Z Up (Legacy)** matches the original behavior but can become singular on vertical tangents.
- **Continuous Z Up** preserves a familiar world-up orientation while carrying it safely through vertical track.
- **Minimum Twist** parallel-transports the frame along the curve to avoid vertical flips.

Cyclic curves also provide automatic, exact-authored, and manual bank seam handling.

## Track actuators

Actuators are authored in piece-local meters with a start, length, speed envelope, and acceleration/braking limits.

| Type | Behavior |
| --- | --- |
| **Transport** | Drives toward a target speed. It can accelerate, brake, stop, hold, and move a train. Use it for drive tires, LSM launches, and lifts. |
| **Friction Brake** | Slows the train and can stop or hold it once it is within its controllable speed. It cannot push the train. |
| **Trim Brake** | Applies a magnetic-style speed cap. It cannot stop, hold, or propel the train. |

Transports provide drive; brakes provide caps. This means a stopped train under a station brake can still be pushed out by a transport after the brake is released by the control program.

## Blocks and ride-control graphs

A block combines three independent layers:

- an occupancy span;
- one or more assigned actuators;
- an editable control node graph.

The train is captured when its front enters the block span. The graph begins at **Block Entered** and can set transport or brake targets, brake to an exact hold point, wait for time/position/speed conditions, set a trigger, release a brake, and dispatch the train. A graph must eventually reach **Release Block** or the train remains captured.

Generated templates provide useful starting graphs:

- **Stopped Launch**
- **Rolling Launch**
- **Standard Lift**
- **Trimmed Brake Zone**
- **Load Station**
- **Unload Station**

Templates generate ordinary editable node trees. Applying a template replaces the block's current graph, so make custom edits after generating it.

## Sensors and trigger channels

Sensors are points measured from the start of a track piece. When the train crosses a sensor, it can run an ordered sequence of **Wait** and **Trigger** actions. A sensor fires once per lap and rearms after the route wraps.

A trigger assigns a numeric value to a named channel. Use that value in any Blender driver expression:

```python
cm_trigger('photo_flash')
```

This can drive lights, gates, effects, visibility, or other animatable properties. Baking adds `cm:` timeline markers at trigger frames.

## Train rigging

Coaster Mixer can create a chain of car-mount empties with spacing measured along the route, attach selected empties, or import an articulated/IK train setup. Standard mounts can follow route distance directly or preserve coupler distance in world space for articulated trains. Mount axes, reversal, height, and individual car spacing remain editable in the **Train** panel.

Optional wheelcarrier helpers create symmetric left/right attachment empties for every main train mount. Wheel-spin bindings drive all pose bones in a selected armature bone collection from cumulative train travel. A binding stores its wheel diameter, local Euler axis, and rotation direction; duplicate a binding to reuse those settings with another bone collection. Removing or changing a binding restores the bones’ authored base rotations.

Coaster Mixer–owned helpers are organized below **Coaster Mixer Generated**, with per-coaster **Train Rig**, **Cameras**, and **Wheelcarriers** collections. User-authored meshes, payload objects, and armatures stay in their existing collections.

The root owns the train's physical settings:

- train length and weight;
- rolling resistance, including curvature-loaded wheel force;
- aerodynamic drag coefficient and frontal area.

See **[Train Rigging and Cameras](Train-Rigging-and-Cameras)** for mount placement modes, axis presets, IK attachment, wheel helpers, wheel-spin ownership, and the generated Outliner hierarchy.

## Ride cameras

After at least two car followers exist, Coaster Mixer can create a ride camera mounted to a car and aimed at a route-driven look-ahead target. Camera controls include:

- mounted car;
- local XYZ seat offset;
- lens and look-ahead distance;
- local XYZ look-ahead target offset;
- deterministic speed- and G-driven shake.

Shake details are shown only while shake is enabled. Each ride camera can be deleted from its header; deletion removes its managed look-ahead helper without touching the mounted car.

Camera shake combines high-frequency travel/speed vibration with slower load-driven arm motion. Both camera framing and shake are deterministic and included in standalone bakes.

## Deterministic simulation and baking

The first timeline frame is simulation time zero: the train begins at **Start Position** with zero speed. Each later frame advances by one scene-frame interval. Results are cached, so backward scrubbing and repeated playback return the same state.

When the quantized state repeats on a circuit, Coaster Mixer detects the cycle and loops it with constant-time lookups. Open routes stop at their final piece.

**Bake Simulation** creates native Blender animation for train and articulated helper transforms, wheel-bone rotations, ride-camera placement and shake, cumulative travel, and speed/G-force metrics. Generated Actions use a **CM Generated - … Bake** name. The visual result continues to play and render when Coaster Mixer is disabled.

Trigger events are still written as `cm:` timeline markers, but arbitrary drivers that call `cm_trigger()` require the add-on and are not converted by the standalone visual bake. **Clear Baked Keys** removes Coaster Mixer’s generated curves, restores managed wheel drivers, rebuilds the trajectory, and resumes live simulation.

See **[Simulation and Baking](Simulation-and-Baking)** for cache behavior, startup diagnostics, keyed metrics, generated Actions, and the complete clear/restore lifecycle.

## Viewport feedback

Optional overlays display actuator spans, braking influence, block occupancy and hold points, sensors, the simulation start cursor, selected control-node influence, and route-wide vertical/lateral force spikes. Force overlays use the simulated speed profile and expose sampling, scale, direction, and color/length clamp controls. Overlays can be hidden during playback to improve viewport performance.
