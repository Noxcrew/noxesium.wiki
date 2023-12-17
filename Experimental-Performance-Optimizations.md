# General Information
Noxesium ships with some experimental performance optimizations for UIs. These are disabled by default but available to enable in an additional tab in Sodium's video settings menu, they are currently not available without Sodium.

When enabling these changes the entire UI will be drawn through Noxesium instead of vanilla, this will mean any other mods's UI elements will completely disappear for now. 

👉 It should be noted that Noxesium also ships some smaller performance optimizations for entity model rendering which are stable and always enabled by default. This page refers exclusively to the UI optimizations.

## Brief explaination
Noxesium's UI performance improvements consist of completely rewriting vanilla's UI code. Vanilla has its own API for drawing GUIs, which has improved a lot since 1.19, but it still leaves a lot of optimization in terms of batching and caching on the table. Noxesium's goal is to create a new API that is fundamentally performant and makes no performance compromises. At the current state of the optimizations, UI drawing takes basically no time to render, whereas in vanilla it takes increasingly more time as fps goes up since the UI is fully redrawn every frame.

## Compatibility
Noxesium's performance improvements are meant to be no compromises and not primarily built for compatibility. If you want compatibility, try out mods like [ImmediatelyFast](https://github.com/RaphiMC/ImmediatelyFast) or [Exordium](https://github.com/tr7zw/Exordium) that implement UI performance improvements in a more compatible way by creating generic improvements. Noxesium approaches it by making the UI optimized first, and then figuring out where it can be supported for others.

Currently, the optimizations are still unstable and not even fully featured on vanilla alone. If other mods's UI elements are kept they would likely run into many issues and I don't want to cause other mod creators to receive tons of invalid reports about bugs and visual issues. The optimizations need to become stable, fully replace vanilla, and support a nice API for other mod authors to use if they wish (fully optionally). Then it can be re-enabled so UI elements from other mods always show up, hopefully without breaking.

## Incompatible mods
- Feather Client: Feather adds the ability to modify's vanilla existing UI elements which will fundamentally not work with Noxesium.