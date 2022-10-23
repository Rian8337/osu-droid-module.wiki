# **WARNING: Not finished.**

This wiki page contains directions for upgrading from v2 to v3.

# Breaking Changes (`semver:major`)

## osu-base

### Hit-object related changes

The scale of hitobjects for osu!droid and osu!standard differs. This means that object stacked positions and radius can be off, especially in osu!droid.

In difficulty calculation, the `Beatmap` class is deep-cloned, so this problem is not present internally. However, a concrete solution was yet to be provided for other use cases.

As such, the following changes have been made:

- `<HitObject>.scale` has been replaced with `<HitObject>.droidScale` and `<HitObject>.osuScale` to better differentiate the scale for osu!droid and osu!standard.
- `<HitObject>.stackedPosition` has been replaced with `<HitObject>.getStackedPosition()`. You are required to pass a game mode of your choice as a parameter.
- `<HitObject>.stackedEndPosition` has been replaced with `<HitObject>.getStackedEndPosition()`. You are required to pass a game mode of your choice as a parameter.
- `<HitObject>.stackOffset` has been replaced with `<HitObject>.getStackOffset()`. You are required to pass a game mode of your choice as a parameter.
- `<HitObject>.radius` has been replaced with `<HitObject>.getRadius()`. You are required to pass a game mode of your choice as a parameter.

### `Mod` class changes

The `Mod` class has received a few changes, namely:

- By default, a `Mod` class will only expose `<Mod>.acronym` and `<Mod>.name`.
- `<Mod>.scoreMultiplier` and `<Mod>.droidOnly` have been removed.
- `<Mod>.isApplicableToDroid()` has been added. This is a typeguard that allows you to check whether a mod can be applied in osu!droid. Using this typeguard will expose `<Mod>.droidRanked`, `<Mod>.droidScoreMultiplier`, and `<Mod>.droidString`.
- `<Mod>.isApplicableToOsu()` has been added. Similar to `<Mod>.isApplicableToDroid()`, this is a typeguard that allows you to check whether a mod can be applied in osu!standard. Using this typeguard will expose `<Mod>.pcRanked`, `<Mod>.pcScoreMultiplier`, and `<Mod>.bitwise`.

### `ModUtil` class changes

With the changes to the `Mod` class, the `ModUtil` class has also been changed to account for those changes, namely:

- `ModUtil.droidStringToMods` now return `(Mod & IModApplicableToDroid)[]`, which exposes osu!droid-related properties.
- `ModUtil.pcModbitsToMods` now return `(Mod & IModApplicableToOsu)[]`, which exposes osu!standard-related properties.

### Removed non-existent osu!droid API endpoints

The `banscore.php` and `rename.php` endpoints for osu!droid API has been removed. Use `user_wipe.php` and `user_rename.php` respectively instead.

### `DifficultyControlPoint` constructor now requires a `generateTicks` property

Due to a change introduced in osu!lazer, this property is now required. It will denote whether sliders should generate ticks when under the effect of this control point.

## osu-difficulty-calculator

### Removed `stats` from `PerformanceCalculationOptions`

Passing `stats` to `<PerformanceCalculator>.calculate` is no longer supported. Pass it in `<DifficultyCalculator>.calculate` instead.

## osu-rebalance-difficulty-calculator

### Removed `stats` from `PerformanceCalculationOptions`

Passing `stats` to `<PerformanceCalculator>.calculate` is no longer supported. Pass it in `<DifficultyCalculator>.calculate` instead.

## osu-droid-utilities

### `Score` class changes

With the changes to the `Mod` class in the base library, `<Score>.mods`'s type has been changed to `(Mod & IModApplicableToDroid)[]`.

## osu-droid-replay-analyzer

### Cursor storage revamp

The `<ReplayAnalyzer>.data.cursorMovement` property didn't have as much utility as a cursor storage. As such, it has been revamped.

Cursors are now stored in `CursorOccurrenceGroup`s, with each group representing a player's action. This improves the methodology overall and allows more utilities to be added.

Changes are:

- `<CursorData>.occurrences` has been removed.
- `<CursorData>.occurrenceGroups` has been added as a new way to store cursor occurrences.
- The `CursorOccurrenceGroup` class has been added. Properties of the class should be self-explanatory with the given name and JSDoc.

Here is an example:

```diff
- const occurrence = firstCursorData.occurrences[0];
- console.log(occurrence.time);
- console.log(occurrence.position.x);
- console.log(occurrence.position.y);
- console.log(occurrence.id);
+ const group = firstCursorData.occurrenceGroups[0];
+ console.log(group.down);
+ console.log(group.down.time);
+ console.log(group.down.position.x);
+ console.log(group.down.position.y);
+ console.log(group.down.id);
+ console.log(group.moves);
+ console.log(group.up);
+ console.log(group.startTime);
+ console.log(group.endTime);
+ console.log(group.allOccurrences);
```

### `ReplayData` class changes

With the changes to the `Mod` class in the base library, `<ReplayData>.convertedMods`'s type has been changed to `(Mod & IModApplicableToDroid)[]`.

# Additions and Changes (`semver:minor`)

## osu-base

### `APIRequestBuilder` will only retry on 500 or 503 requests

Previously, the class would retry on all requests. This behavior doesn't make sense for HTTP error codes other than `5xx`, and thus has been changed.

### Static class `Playfield`

This class contains playfield-related things. Currently, this only includes the playfield's base size (512x384).

### Brent root-finding algorithm

As a preparation for statistical accuracy pp, the Brent root-finding algorithm has been implemented and can be accessed via the `Brent` class.

This class shares the same implementation as Math.NET Numerics.

### Error function calculators

As a preparation for statistical accuracy pp, error function calculators have been added and can be accessed via the `ErrorFunction` class. Currently, only regular, complementary, and inverse error functions are available.

### Polynomial utilities

To support the implementation of error function calculators, a `Polynomial` utility class has been added. Currently, its only use case is to calculate polynomials.

# Bug Fixes (`semver:patch`)

## osu-base

### `RGBColor` equality fix

The alpha component of the class is now compared as well.

### Fixed storyboard elements displaying too late

This is due to incorrect start time allowances.

### Fixed storyboard animation starting at an incorrect time