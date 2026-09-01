# Simulation, Metrics, Overlays, and Baking

## Deterministic timeline model

Frame `0` is simulation time zero: the train starts at **Start Position** with zero speed. Each timeline frame advances one `1 / scene FPS` step. Coaster Mixer memoizes the resulting trajectory, so playing, jumping, and scrubbing backward return the same state.

On a circuit, stops and block captures are quantized to frame boundaries. When the full state repeats, Coaster Mixer records the cycle and resolves later frames with constant-time lookups. On an open route, the train stops at the dead end.

Changing route topology, hardware, control programs, physical values, or the start position invalidates relevant caches. **Recompute Simulation** explicitly starts a clean trajectory when diagnosing an edit.

## Starting at the station

The track conceptually starts at the station exit. The house button beside **Start Position** finds the last block’s final controlled move/hold point and places the initial train there, normally near the end of the route. The train begins parked, runs the remaining station actions, then dispatches through route zero.

The car-creation and car-length dialogs can resize a seam station to match the proposed train length while keeping its exit fixed at route zero.

## Live metrics

The **Live Metrics** box reports:

- signed speed in m/s and km/h;
- unwrapped train-front distance and wrapped route position;
- longitudinal G from speed change;
- signed lateral G from curvature;
- signed vertical G including gravity and track orientation;
- total apparent G.

During live simulation these values come from the deterministic trajectory and route geometry. During a standalone bake the panel reads keyed scene properties, so the displayed baked metrics match add-on-free playback.

## Viewport overlays

The Simulation tab can display:

- actuator spans and braking influence;
- block occupancy spans and hold points;
- selected control-node influence/targets;
- the green simulation start arrow;
- vertical and lateral force spikes along the route.

Force overlays use the simulated route speed profile rather than one global speed. Configure vertical/lateral visibility, sampling distance, spike scale, and the G-value used to clamp color and length. Colored force segments are batched for viewport performance. **Hide Overlays While Playing** is available whenever at least one overlay is active.

## Startup diagnostics

Before playback, **Startup Check** warns about common deterministic failures:

- simulation disabled;
- empty/invalid route;
- start position inside hardware assigned to a different block span;
- active block program warnings;
- no powered Transport or positive Set Transport Target capable of moving the train from rest.

Remember that Friction Brakes can hold but cannot push, and Trim Brakes cannot stop or propel.

## Standalone visual bake

**Bake Simulation** uses the selected preview range when enabled, otherwise the scene frame range. It creates dense linear native Blender animation for:

- train-front route distance and cumulative travel;
- all managed train, articulated, wheelcarrier, and look-ahead helper transforms;
- ride-camera position, aim, roll, and deterministic shake;
- managed wheel-bone rotations;
- speed, lateral G, vertical G, longitudinal G, and total G scene properties.

Generated Actions are named **CM Generated - … Bake**. Once baked, Coaster Mixer disables live simulation so its frame handler cannot compete with the native curves. The visual coaster then plays and renders with the add-on disabled.

### Trigger exception

Trigger events are retained as `cm:` timeline markers. Coaster Mixer does not yet inspect arbitrary Blender drivers and replace `cm_trigger()` consumers with native animation, so those consumers still require the add-on.

## Returning to live simulation

After re-enabling Coaster Mixer, click **Clear Baked Keys**. The operation:

1. removes Coaster Mixer’s generated object, camera, wheel, travel, and metric curves;
2. removes baked scene metric properties;
3. restores managed wheel-spin drivers;
4. invalidates the baked/cached trajectory;
5. re-enables live simulation;
6. evaluates the current timeline frame immediately.

This works even after the file was played or scrubbed while the add-on was disabled.
