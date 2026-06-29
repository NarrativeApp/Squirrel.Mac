# Building this ShipIt (Electron 42 + EPD-3016 relaunch fix)

This branch = `Squirrel/Squirrel.Mac@0e5d146` (Electron **42.5.0** DEPS pin)
+ Electron v42.5.0's `patches/squirrel.mac/*` (15 patches, applied in `.patches`
order) + one NarrativeApp commit fixing the rename-relaunch (`ShipIt-main.m`).

Goal: a universal (arm64 + x86_64) `ShipIt` binary, byte-equivalent to Electron
42's stock ShipIt **except** our one relaunch fix, to drop into
`Squirrel.framework/Versions/A/Resources/ShipIt` via Narrative-Select's
`patch-shipit/patchShipIt.js` afterPack hook.

## Dependency pins (from electron/electron v42.5.0 DEPS)

| dep         | repo                                   | pin (sha)   |
|-------------|----------------------------------------|-------------|
| Squirrel.Mac base | github.com/Squirrel/Squirrel.Mac | `0e5d146`   |
| ReactiveObjC      | github.com/ReactiveCocoa/ReactiveObjC | `74ab5ba` |
| Mantle            | github.com/Mantle/Mantle         | `2a8e212`   |

> ⚠️ The `0e5d146` source `#import`s `<ReactiveObjC/…>` (32 sites), but the
> checked-in `Squirrel.xcodeproj` still compiles the **old ReactiveCocoa 2.x**
> from `Carthage/Checkouts/ReactiveCocoa/…` and links `ReactiveCocoa.framework`.
> Electron never hits this because it builds Squirrel.Mac via **GN**, not this
> xcodeproj. So a plain `xcodebuild -scheme shipit` will NOT compile as-is — the
> RAC dependency must be moved to ReactiveObjC first. Pick a route below.

## Route A — GN (recommended for provenance; what upstream actually does)

Produces a binary byte-identical to stock 42 ShipIt + our patch. Heavy (full
Electron checkout) but deterministic and re-pinnable per major.

1. `gclient`-sync an Electron `v42.5.0` source tree (standard Electron build env).
2. Replace `src/electron/patches/squirrel.mac/` so it includes our extra patch,
   OR point the `squirrel.mac` DEPS entry at this branch.
3. Build just the ShipIt target:
   `ninja -C out/Release shipit` (target name from `build_add_gn_config.patch`).
4. Grab the universal `ShipIt` from the build output.

## Route B — Xcode (lighter; needs a one-time ReactiveObjC relink)

Faster to iterate, but the binary isn't guaranteed byte-identical to stock and
the project needs RAC repointed from ReactiveCocoa → ReactiveObjC:

1. Clone deps at their pins:
   - `ReactiveObjC@74ab5ba`, `Mantle@2a8e212`.
2. Repoint the project's RAC dependency to ReactiveObjC. Either:
   - swap the `Carthage/Checkouts/ReactiveCocoa` submodule for ReactiveObjC and
     fix the `project.pbxproj` file references to ReactiveObjC's file layout, or
   - build `ReactiveObjC.framework` + `Mantle.framework` standalone and change
     the `shipit` target to **link the prebuilt frameworks** instead of
     compiling RAC/Mantle from source (drop the `Carthage/Checkouts/*` sources
     from the target, add `FRAMEWORK_SEARCH_PATHS`).
3. Build universal:
   ```sh
   xcodebuild -project Squirrel.xcodeproj -scheme shipit \
     -configuration Release ARCHS="arm64 x86_64" ONLY_ACTIVE_ARCH=NO \
     CODE_SIGNING_ALLOWED=NO build
   ```
4. `lipo -info` the result to confirm arm64 + x86_64, then copy to
   `Narrative-Select/patch-shipit/ShipIt-mac-universal`.

(The 2024 fork used Route B with ReactiveCocoa because the old source imported
ReactiveCocoa; the only new work is the RAC→ReactiveObjC repoint.)

## After building

The afterPack hook (`patch-shipit/patchShipIt.js`) copies the universal binary
over the stock ShipIt; afterPack runs before afterSign, so it's signed +
notarized normally. Validate with the rename auto-update test (the failure this
fixes).
