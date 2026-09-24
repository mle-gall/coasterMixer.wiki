# Track Design (alpha)

Track Design is integrated into Coaster Mixer under **3D View → N → Track**.
Author complete coaster tracks section by section, edit their resulting geometry,
and optionally work on disconnected figures before connecting them into the track.
An **ALPHA** notice appears at the top of the panel.

## Build and edit a track

1. Choose **Add Straight Element**, or **Shift+A → Add Track Segment**.
   With no selected endpoint, creation uses the 3D cursor. At a selected endpoint,
   the straight extends that track along its evaluated direction.
2. Select Location markers on the resulting curve and move them with **G** or
   the arrows. The original source curve stays abstracted from ordinary editing.
   Location nodes control position; use a Bearing node to impose heading/slope.
3. **Shift-click** to select several nodes. The active node is the main selection.
   **Add Node** inserts at the sole selected node, or halfway between the active
   node and its closest selected neighbor along the same element.
4. Set an element's **Provisional Entry Speed** when working before operational
   speeds are available, including on disconnected figures.
   This does not insert a drive, brake, or speed constraint.
5. Extend either endpoint, add intermediate nodes, and tune their influence.
   Use **Ctrl+Alt+G** to slide a node along the track.
6. Choose **Attach to Coaster** when ready for ride setup. When the start has no
   predecessor, attachment creates a straight station run behind the evaluated
   start, using the selected station length. Creating track alone does not
   select it as the coaster root or create hardware.

The generated track is used by Coaster Mixer's route and force overlays.
Disconnected splines can be authored in one object; separate an element into a
piece before connecting it to an operational route, which uses each piece's
first spline.

## Node types

| Type | Controls |
| --- | --- |
| Location | Position on the evaluated track, including endpoint and intermediate controls. |
| Bearing | Heading and slope; use native rotation or precise angle fields. |
| Bank | Roll around the direction of travel. |
| Radius | Signed horizontal and vertical radii in world space. |
| Force | Captured vertical/lateral force curves and relative roll, edited over an influence zone. |

Each modifier has **Influence Before / After**, **Falloff**, and **Strength**.
Influence arrows face outward from the node. Use the N-panel for precise values.
Legacy Speed nodes are retained as inactive data; provisional speed belongs to
the element instead.

## Node Layers and selection

The **Node Layers** browser includes **Add Node**, **Delete Node**, enable toggles,
collapsible groups, strength, and **Earlier / Later** order controls.

A node is grouped beneath the latest earlier modifier whose influence overlaps
on the same element. Other earlier overlaps are listed for the selected node.
Moving a node, resizing its influence, or changing evaluation order automatically
updates this hierarchy. This is an influence dependency view, not Blender object
parenting. Disabled nodes remain in the hierarchy so their planned relationships
stay visible.

The numbers show evaluation order. Grouping does not silently reorder modifiers;
use Earlier / Later to control which layer modifies the preceding result.
Zero strength bypasses a modifier. Later layers can change earlier results.

Overlapping viewport labels stack into a readable column in their node colors.
Click overlapping markers to cycle through them, or use the selected-node picker
and **Cycle Overlapping Nodes**.

## Force and roll editing

Adding a Force node captures forces from the incoming modifier stack using the
element's provisional entry speed. The captured reference preserves the existing
track shape; editing the curves applies a blended change within the influence
zone. Multiple Force nodes can overlap in the chosen layer order.

Choose **Open Force Editor**, then click the highlighted pane to replace it.
Forces and roll use separate Graph Editor channel views so their scales remain
usable. Force values are in G; roll is in degrees relative to the zone-entry frame.
Native Blender Bézier keys and handles, snapping, and key editing remain available.

Capture measures the curve at uniform arc-distance intervals with a local cubic
fit over approximately 2 m to reduce numerical noise. It then reduces keys and
checks Blender's Bézier interpolation against the measured samples within
0.02 G for force and 0.25 degrees for roll. Auto-clamped handles are used by
default. Abrupt geometry changes below the measurement span may be softened.

**Recapture Incoming Forces** explicitly replaces that node's curve edits with
a fresh measurement of its preceding layers; this operation is undoable.
Changing an earlier modifier does not silently overwrite authored keys.

This is a provisional point-mass shaping model with gravity and optional constant
coast loss, not a full-train inverse solver. Rider-frame X is lateral, Y is
longitudinal, and Z is vertical. Vertical/lateral curves are editable;
longitudinal force is derived rather than resolved by adding hidden propulsion.
Blended targets and final measured forces can differ. A stalled figure requires
a viable provisional entry condition. Operational route overlays use the ride
simulation and can predict different forces.

## Display and units

Under **Overlays**, enable wireframe bi-, tri-, or quadri-tube previews, adjust
gauge and backbone height, and optionally color the right tube red and left tube
green. These are design guides, not generated track meshes.

In Coaster Mixer's add-on preferences, choose **m/s** or **km/h**. Bare speed
numbers use that preference; explicit units override it, for example
`20 ms`, `20 m/s`, `72 kmh`, or `72 km/h`. Values are stored internally in m/s.

## Connections and limits

The connection workflow can keep geometry and measure achieved force targets.
The older scalar-target fitter also supports geometry fitting, but automatic
reconciliation of captured Force F-curves to connected entry speed is not
implemented. Inspect operational forces after attachment or connection.

Profiles provide configurable force, slope, bank, twist-per-distance, radius,
duration, and swept-clearance checks. Configure their limits explicitly.
Standard/edition/category fields are references; this alpha does not bundle
verified ASTM class tables or certify compliance. A successful sampled connection
check is historical and can be invalidated by subsequent edits.

See [Connecting design figures](Connecting-Design-Figures) for the connection
transaction and its current limitations.
