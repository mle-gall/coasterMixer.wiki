# Changelog

## 0.3.0-alpha.12

This maintenance alpha clarifies the track-authoring workflow and streamlines development packaging.

- Document complete track authoring, with disconnected figures as an optional workflow.
- Update the Track Design guide and release documentation.
- Build and install only the Coaster Mixer extension during local development.

Install `coaster_mixer-0.3.0-alpha.12.zip` through Blender’s Install from Disk.

## 0.3.0-alpha.11

This alpha introduces integrated track design inside Coaster Mixer.

### Highlights

- Author coaster tracks section by section and extend their evaluated endpoints from the Track panel or Shift+A.
- Shape the resulting curve with Location, Bearing, Bank, Radius, and Force nodes; control local influence, falloff, strength, and modifier order.
- Browse collapsible Node Layers with automatic overlap grouping, direct Add/Delete controls, multi-selection, and stacked viewport labels.
- Capture incoming forces into sparse, smooth Bézier F-curves and edit forces and roll in separate Graph Editor views. Capture uses stable distance-based measurement and error-bounded key reduction.
- Preview wireframe bi-, tri-, and quadri-tube track guides, with gauge, backbone height, and optional red-right/green-left colors.
- Set provisional entry speeds for isolated figures and choose m/s or km/h for speed inputs and displays.
- Explicitly attach authored track to ride simulation, create a station run when no predecessor exists, and check connections against configured design profiles.
- Mark Track Design as an alpha feature.

### Fixes and compatibility

- Free Location-node tangents unless a Bearing layer imposes direction.
- Preserve existing geometry while extending moved endpoints and shift hardware by the added evaluated distance.
- Keep the source track selectable while displaying and editing the evaluated result.
- Preserve node identity, selection, force references, and modifier order across edits and save/load.
- Keep older force-section data readable.

### Current limitations

Force editing is a provisional point-mass, locally blended shaping workflow.
The approximately 2 m measurement window may soften smaller geometric changes.
Captured Force F-curves are not automatically reconciled to connected operational
entry speeds. Design profile checks do not include verified ASTM class tables or
certify compliance.

### Validation

36 headless Blender regression scripts pass, covering design, force capture,
connections, station attachment, selection, layers, labels, units, legacy data,
ride controls, overlays, and train alignment. The simulation benchmark retains the
same trajectory and detected cycle. The viewport UI was also checked in Blender.

Install `coaster_mixer-0.3.0-alpha.11.zip` through Blender's Install from Disk.
Reload the add-on or restart Blender after saving your scene to load updated code.
For older noisy Force curves, **Recapture Incoming Forces** creates the new
Bézier capture; it replaces that node's current curve edits and supports Undo.
