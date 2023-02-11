This wiki page contains directions for upgrading from v2 to v3.

# Breaking Changes (`semver:major`)

## osu-base

### `HitObject` changes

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

- `ModUtil.droidStringToMods` now returns `(Mod & IModApplicableToDroid)[]`, which exposes osu!droid-related properties.
- `ModUtil.pcModbitsToMods` now returns `(Mod & IModApplicableToOsu)[]`, which exposes osu!standard-related properties.

### Removed non-existent osu!droid API endpoints

The `banscore.php` and `rename.php` endpoints for osu!droid API have been removed. Use `user_wipe.php` and `user_rename.php` respectively instead.

### `DifficultyControlPoint` constructor now requires a `generateTicks` property

Due to a change introduced in osu!lazer, this property is now required. It will denote whether sliders should generate ticks when under the effect of this control point.

### `<BeatmapHitObjects>.add()` only accepts `Circle`s, `Slider`s, and `Spinner`s

To avoid adding incorrect hitobjects such as a `SliderTick` or `SliderRepeat`, the parameter type has been changed to `(Circle | Slider | Spinner)[]`.

### `<BeatmapHitObjects>.removeAt()` now returns `Circle | Slider | Spinner` as opposed to `HitObject`

Following the change above, it only makes sense to also change the return type of this method.

### `<Slider>.nestedHitObjects` can only contain `SliderHead`s, `SliderTick`s, `SliderRepeat`s, and `SliderTail`s

This is another type-safety improvement on top of the changes above.

### Renamed enums

The following enums have been renamed to match naming conventions:

- `modes` --> `Modes`
- `objectTypes` --> `ObjectTypes`
- `rankedStatus` --> `RankedStatus`
  - `GRAVEYARD` --> `graveyard`
  - `WIP` --> `wip`
  - `PENDING` --> `pending`
  - `RANKED` --> `ranked`
  - `APPROVED` --> `approved`
  - `QUALIFIED` --> `qualified`
  - `LOVED` --> `loved`

## osu-difficulty-calculator

### Difficulty attributes revamp

Previously, it was not convenient to calculate difficulty and performance in the osu! way (that is caching the result of difficulty calculation in the form of difficulty attributes for use in performance calculation later). To support this, `PerformanceCalculator`s now accept a `DifficultyAttributes` object instead of a whole `DifficultyCalculator` instance.

```diff
const rating = new OsuDifficultyCalculator(beatmap).calculate();
- const performance = new OsuPerformanceCalculator(rating).calculate();
+ const performance = new OsuPerformanceCalculator(rating.attributes).calculate();
```

### Removed `stats` from `PerformanceCalculationOptions`

Passing `stats` to `<PerformanceCalculator>.calculate` is no longer supported. Pass it in `<DifficultyCalculator>.calculate` instead.

### `<DifficultyHitObject>.opacityAt` now requires a `mode` parameter

Due to differences in how the Hidden mod works between osu!droid and osu!standard, this method now requires a gamemode parameter in order to calculate an object's opacity at a given time properly.

## osu-rebalance-difficulty-calculator

### Difficulty attributes revamp

Previously, it was not convenient to calculate difficulty and performance in the osu! way (that is caching the result of difficulty calculation in the form of difficulty attributes for use in performance calculation later). To support this, `PerformanceCalculator`s now accept a `DifficultyAttributes` object instead of a whole `DifficultyCalculator` instance.

```diff
const rating = new OsuDifficultyCalculator(beatmap).calculate();
- const performance = new OsuPerformanceCalculator(rating).calculate();
+ const performance = new OsuPerformanceCalculator(rating.attributes).calculate();
```

### Removed `stats` from `PerformanceCalculationOptions`

Passing `stats` to `<PerformanceCalculator>.calculate` is no longer supported. Pass it in `<DifficultyCalculator>.calculate` instead.

### `<DifficultyHitObject>.opacityAt` now requires a `mode` parameter

Due to differences in how the Hidden mod works between osu!droid and osu!standard, this method now requires a gamemode parameter in order to calculate an object's opacity at a given time properly.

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

### Renamed enums

Enums have been renamed to match naming conventions:

- `movementType` --> `MovementType`
  - `DOWN` --> `down`
  - `MOVE` --> `move`
  - `UP` --> `up`
- `hitResult` --> `HitResult`
  - `RESULT_0` --> `miss`
  - `RESULT_50` --> `meh`
  - `RESULT_100` --> `good`
  - `RESULT_300` --> `great`

### Two hand detection overhaul

The two-hand detection was completely overhauled. It now uses an entirely different algorithm underneath and the `check()` method returns an object indicating the amount of two-handed note count and whether the score is assumed to be two-handed.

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

### Increased performance when inserting a new hitobject or timing point

Since the array is already sorted, binary search can be used as opposed to linear search, improving runtime complexity.

### `<BeatmapControlPoints>.clear()` and `<ControlPointManager>.clear()`

Use the first method to remove *all* timing points and the second method to remove all specific timing points (i.e. difficulty timing points).

## osu-difficulty-calculator

### `<DroidPerformanceCalculator>.applyTapPenalty()`

This method allows `DroidPerformanceCalculator`s to apply a dynamic tap penalty without having to recalculate everything.

### `<DroidPerformanceCalculator>.applyAimSliderCheesePenalty()`, `<DroidPerformanceCalculator>.applyFlashlightSliderCheesePenalty()`, and `<DroidPerformanceCalculator>.applyVisualSliderCheesePenalty()`

These methods allow `DroidPerformanceCalculator`s to apply a dynamic aim, flashlight, and visual slider cheese penalty without having to recalculate everything.

### Changes to osu!droid difficulty and performance algorithm

Feel free to read them [here](https://docs.google.com/document/d/16mLH0FKrl4fyaUU4MQQXzkDmFXj4CtaNUE1bpke97Gw/edit?usp=sharing) and [here](https://docs.google.com/document/d/1mFSYrZPGhTxr3DPGUNHPcAoIlrQS77l3FhZJsajer38/edit?usp=sharing).

## osu-rebalance-difficulty-calculator

### `<DroidPerformanceCalculator>.applyTapPenalty()`

This method allows `DroidPerformanceCalculator`s to apply a dynamic tap penalty without having to recalculate everything.

### `<DroidPerformanceCalculator>.applyAimSliderCheesePenalty()`, `<DroidPerformanceCalculator>.applyFlashlightSliderCheesePenalty()`, and `<DroidPerformanceCalculator>.applyVisualSliderCheesePenalty()`

These methods allow `DroidPerformanceCalculator`s to apply a dynamic aim, flashlight, and visual slider cheese penalty without having to recalculate everything.

### Changes to osu!droid difficulty and performance algorithm

Feel free to read them [here](https://docs.google.com/document/d/16mLH0FKrl4fyaUU4MQQXzkDmFXj4CtaNUE1bpke97Gw/edit?usp=sharing) and [here](https://docs.google.com/document/d/1mFSYrZPGhTxr3DPGUNHPcAoIlrQS77l3FhZJsajer38/edit?usp=sharing).

## osu-droid-utilities

### `<Score>.oldStatistics`

This new property indicates whether the score was set in version 1.6.7 or lower of the game. Useful when wanting to calculate a beatmap's statistics with `MapStats` as you don't need to analyze the replay anymore.

### Use built-in crypto API as opposed to third-party library

This gives a significantly smaller size when the module is installed.

## osu-droid-replay-analyzer

### Slider cheese checker

This is another checker that lets you check whether a score has cheesed relevant sliders. The `check()` method returns an object that denotes the aim, flashlight, and visual penalty to be applied to `DroidPerformanceCalculator`s.

# Bug Fixes (`semver:patch`)

## osu-base

### Fixed stack positions of `HitObject`s for osu!droid

After some investigation, it turns out the stack multiplier for osu!droid is -4 as opposed to -6.4.

### `RGBColor` equality fix

The alpha component of the class is now compared as well.

### Fixed storyboard elements displaying too late

This is due to incorrect start time allowances. Port of osu!lazer fix.

### Fixed storyboard animation starting at an incorrect time

Port of osu!lazer fix.

### Fixed beatmap maximum score calculation taking more slider ticks than it should

This resulted in more score value than it should be.

## osu-difficulty-calculator

### Fixed accuracy in performance calculation capable of reaching a negative number

It *is* possible to define a negative `n300` count, in which case the resulting number will be negative.

## osu-rebalance-difficulty-calculator

### Fixed accuracy in performance calculation capable of reaching a negative number

It *is* possible to define a negative `n300` count, in which case the resulting number will be negative.

## osu-droid-replay-analyzer

### Fixed hit error calculation when slider breaks are present

The accuracy of sliders is set to `floor(50 hit window)ms + 13ms` if their head was not hit:

https://github.com/osudroid/osu-droid/blob/6306c68e3ffaf671eac794bf45cc95c0f3313a82/src/ru/nsu/ccfit/zuev/osu/game/Slider.java#L821

In such cases, the slider should be skipped, however they weren't.