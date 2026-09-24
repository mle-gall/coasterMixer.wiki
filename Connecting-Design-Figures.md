# Connecting design figures

Open **N → Track → Track Design**. Connections use Mixer's existing
piece graph, so the accepted result feeds route placement, hardware/controller
simulation, and the route force overlay.

Captured Force F-curves support fixed-geometry connection checks, but automatic
fitting to the connected entry speed is not implemented. The scalar-target fitter
described below remains available for legacy scalar Force nodes.

## Workflow

1. Keep the upstream track as the scene's **route root**. Each operational piece
   uses its first spline. For a figure authored as another spline on that object,
   select the figure in Curve Edit Mode and use **Separate Element as Piece**.
   Its nodes and provisional entry condition move with it. The original first
   spline and its hardware stay on the original object.
2. Expand **Design Profile** and configure the route root's design limits.
   The initial numeric values are placeholders, not manufacturer or standard
   recommendations. Enable **I have configured these design limits** after
   entering the intended values.
3. Select the floating figure or one of its nodes, then **Connect Figure to
   Route…**. The figure must be a single open curve with no existing graph links.
   This MVP appends to the active open route end, including a reversed tail piece.
4. Choose a reconciliation mode:
   - **Keep geometry · update force targets:** leaves the figure's world position,
     native controls, banking, and evaluated shape unchanged. Force XYZ targets
     become the achieved values from the connected run. Profile limits never change.
   - **Preserve force targets · fit geometry:** retains authored force values and
     fits the figure's local force-node curvature. Each trial replays the entire
     upstream route; it does not merely substitute one entry-speed number. Force
     influences must stay inside the figure so its endpoints remain fixed.
5. Choose the motion source:
   - **Scene operation:** the scene's simulation start, zero initial speed, current
     train settings, and all actual route hardware/controllers.
   - **Provisional root entry:** starts at the root's provisional entry speed,
     still including route hardware/controllers. This is labelled a design
     prediction, not the final operational speed. The figure's old provisional
     entry condition is retained for isolated work.
6. A gap creates a cubic Bezier connector with endpoint tangents and bank matching
   the adjacent pieces. **Connector handle / gap** controls its handle lengths.
   The figure itself is never translated or rotated. Already coincident endpoints
   can connect directly if tangent and bank match.
7. The candidate runs off-scene. Successful sampled checks commit the graph and
   modifier changes together. Failure or Escape leaves the authored figure and
   graph unchanged. Normal undo/redo includes the accepted connection.

The fit makes up to three sequential passes across the figure's force nodes,
checking all enabled axes again after each pass. It can report unresolved coupled
constraints; it is not a global track optimizer. Y remains an acceptance check,
not hidden drive/brake actuation. The connector is checked but not automatically
optimized. If it fails, reposition the figure, change handle reach, or author an
intermediate piece. No force, geometry, entry, or manufacturer limit is silently
relaxed to make a connection pass.

Connected force-node readouts replay the selected connection motion source.
Isolated provisional force vectors remain separately labelled; the Mixer route
force overlay uses scene operation. **Last connection** is historical, not a live
validity certificate. Editing a connected route can invalidate its previous
checks; this MVP does not continuously lock or repair connections. Reconciliation
of an already connected figure is not yet exposed as a separate transaction.

## Profile checks implemented

The profile lives on the route root and is independent of figure targets.

| Setting | Check |
| --- | --- |
| Minimum / maximum XYZ G | Signed rider-frame instantaneous limits, checked against connected motion. |
| Maximum bank | Absolute authored/evaluated track tilt. |
| Maximum slope | Absolute angle of the tangent above/below horizontal. |
| Maximum bank change | Change in tilt per metre, in degrees/m; this is not Frenet torsion or degrees/s. |
| Minimum radius | Curvature sampled over a finite arc interval. |
| Manufacturer duration rule | An axis, above/below threshold in G, and maximum continuous exceedance time; crossings are interpolated linearly. Multiple rules all apply. |
| Clearance cross-section | Optional closed polygon swept along the banked track frame to detect nonadjacent swept-surface intersections. |

Duration rules are additional restrictions. They cannot override an instantaneous
limit, and a future standards evaluator must also remain an independent mandatory
check so manufacturer rules can only narrow its allowed conditions.

For a clearance cross-section, author one closed **POLY** spline with 3–64 vertices
in local XY. X is lateral and Y is up, mapped onto the track's rider XZ plane.
Coordinates are metres; apply object scale. Location and rotation only arrange the
source drawing in the workspace. Include the desired clearance margin in the
polygon itself. An invalid or self-intersecting polygon is rejected. CAD import
(including DWG) is not bundled; use a Blender polygon curve as the vector input.

Geometry and clearance are sampled at 0.25 m. Force checks cover each simulation
frame and intermediate 0.25 m positions. Motion uses scene FPS and a 120 s horizon;
station holds are allowed, but an unreached end or reversed motion is unresolved.
Geometry checks have a 12.5 km route budget; clearance has a 40,000-vertex budget.
Exceeding a budget reports unresolved rather than silently skipping checks.
Clearance excludes adjacent sweep cells and does not test scenery/supports,
longitudinal vehicle overhang, seat-specific motion, or all operating cases.
The present implementation checks one rider frame at the train front.

## Standards data and remaining validation

**Standard / edition** and **Restraint / rider category** are presently references
only. They do not select verified tables. No ASTM numerical presets or class mapping have been invented.

A standards adapter needs the exact edition and source tables, applicable rider
and restraint categories, axis/sign conventions, filtering, duration definitions,
combined-axis rules, and any transition/onset criteria required by that edition.
The custom continuous-threshold manufacturer rule above is **not** an ASTM method.
Reusable profile/class libraries and standard-specific evaluation remain work to
complete once the authoritative data is available. Sampled design checks must not
be presented as ASTM certification or complete ride-safety validation.

## Verification

`bench_design_connections.py` checks extraction/ownership, staged geometry fitting,
fixed-geometry target updates, actual upstream drive, rejection of unreached runs,
force/duration/slope failures, cancellation, clearance crossings, graph integration,
and undo/redo. Existing design, evaluator, and simulation regressions remain part
of local delivery checks.
