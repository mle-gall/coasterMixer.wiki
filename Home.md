# Coaster Mixer Wiki

Coaster Mixer is a Blender 5.x add-on for turning Blender curves into a connected, animated rollercoaster. It combines track authoring, ride-control logic, deterministic physics, train rigging, and ride cameras in the **Coaster** tab, with the integrated alpha designer in the **Track** tab of the 3D View sidebar.

Current release: **[v0.3.0-alpha.11](https://github.com/mle-gall/coasterMixer/releases/tag/v0.3.0-alpha.11)** — integrated track design, modifier layers, and force-curve editing. See the [changelog](Changelog).

## Start here

- **[Track Design (alpha)](Track-Design)** — author and edit coaster tracks with Location, Bearing, Bank, Radius, and Force layers; optionally build disconnected figures.
- **[Usage Guide](Usage-Guide)** — install the add-on and build a working coaster from a curve.
- **[Feature Rundown](Feature-Rundown)** — understand track pieces, switches, actuators, blocks, sensors, train followers, cameras, and simulation.
- **[Train Rigging and Cameras](Train-Rigging-and-Cameras)** — create or attach standard/articulated trains, configure wheel systems, and author ride cameras.
- **[Simulation and Baking](Simulation-and-Baking)** — understand deterministic playback, force metrics/overlays, and add-on-free visual baking.
- **[Troubleshooting and Limitations](Troubleshooting-and-Limitations)** — diagnose common setup problems and review current constraints.

## The basic workflow

1. Create or import one or more Blender Curve objects.
2. Choose a curve as the coaster **Root**.
3. Add track actuators and connect additional curve pieces.
4. Create blocks and assign ride-control graphs where controlled behavior is needed.
5. Create car mounts or attach an existing standard/IK train rig, then configure optional wheel carriers and wheel-spin bindings.
6. Enable the simulation and play or scrub the timeline.
7. Optionally create a ride camera and create a standalone visual bake for rendering or playback without the add-on enabled.

Coaster Mixer currently uses the first spline of each Curve object. Distances use meters. Speed displays and inputs support m/s or km/h through add-on preferences; storage remains in m/s.

## Video walkthrough

[Watch the full coaster setup walkthrough on YouTube](https://www.youtube.com/watch?v=QcXsMtAH3MY).

## Project links

- [README](../README)
- [License](../LICENSE) — GNU GPL v3 or later
