//[KAdaptiveUI](../../../index.md)/[io.github.tbib.kadaptiveui.date_picker](../index.md)/[AdaptiveDatePickerState](index.md)

# AdaptiveDatePickerState

@Stable

@Stable

@Stable

expect class [AdaptiveDatePickerState](index.md)(initialSelectedDateMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, initialDisplayedMonthMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, yearRange: [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html), initialMaterialDisplayMode: DisplayMode, initialUIKitDisplayMode: [UIKitDisplayMode](../-u-i-kit-display-mode/index.md))

@Stable

@Stable

@Stable

actual class [AdaptiveDatePickerState](index.md)(val initialSelectedDateMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, val initialDisplayedMonthMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, val yearRange: [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html), val initialMaterialDisplayMode: DisplayMode, val initialUIKitDisplayMode: [UIKitDisplayMode](../-u-i-kit-display-mode/index.md))

@Stable

@Stable

@Stable

actual class [AdaptiveDatePickerState](index.md)(val initialSelectedDateMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, val initialDisplayedMonthMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, val yearRange: [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html), val initialMaterialDisplayMode: DisplayMode, val initialUIKitDisplayMode: [UIKitDisplayMode](../-u-i-kit-display-mode/index.md))

A state object that can be hoisted to observe the date picker state. See [rememberAdaptiveDatePickerState](../remember-adaptive-date-picker-state.md).

The state's [selectedDateMillis](selected-date-millis.md) will provide a timestamp that represents the *start* of the day.

A state object that can be hoisted to observe the date picker state. See [rememberAdaptiveDatePickerState](../remember-adaptive-date-picker-state.md).

The state's [selectedDateMillis](selected-date-millis.md) will provide a timestamp that represents the *start* of the day.

A state object that can be hoisted to observe the date picker state. See [rememberAdaptiveDatePickerState](../remember-adaptive-date-picker-state.md).

The state's [selectedDateMillis](selected-date-millis.md) will provide a timestamp that represents the *start* of the day.

#### Parameters

common

| | |
|---|---|
| initialSelectedDateMillis | timestamp in *UTC* milliseconds from the epoch that represents an initial selection of a date. Provide a `null` to indicate no selection. Note that the state's [selectedDateMillis](selected-date-millis.md) will provide a timestamp that represents the *start* of the day, which may be different than the provided initialSelectedDateMillis. |
| initialDisplayedMonthMillis | timestamp in *UTC* milliseconds from the epoch that represents an initial selection of a month to be displayed to the user. In case `null` is provided, the displayed month would be the current one. |
| yearRange | an [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html) that holds the year range that the date picker will be limited to |
| initialMaterialDisplayMode | an initial DisplayMode that this state will hold |

apple

| | |
|---|---|
| initialSelectedDateMillis | timestamp in *UTC* milliseconds from the epoch that represents an initial selection of a date. Provide a `null` to indicate no selection. Note that the state's [selectedDateMillis](selected-date-millis.md) will provide a timestamp that represents the *start* of the day, which may be different than the provided initialSelectedDateMillis. |
| initialDisplayedMonthMillis | timestamp in *UTC* milliseconds from the epoch that represents an initial selection of a month to be displayed to the user. In case `null` is provided, the displayed month would be the current one. |
| yearRange | an [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html) that holds the year range that the date picker will be limited to |
| initialMaterialDisplayMode | an initial DisplayMode that this state will hold |

material

| | |
|---|---|
| initialSelectedDateMillis | timestamp in *UTC* milliseconds from the epoch that represents an initial selection of a date. Provide a `null` to indicate no selection. Note that the state's [selectedDateMillis](selected-date-millis.md) will provide a timestamp that represents the *start* of the day, which may be different than the provided initialSelectedDateMillis. |
| initialDisplayedMonthMillis | timestamp in *UTC* milliseconds from the epoch that represents an initial selection of a month to be displayed to the user. In case `null` is provided, the displayed month would be the current one. |
| yearRange | an [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html) that holds the year range that the date picker will be limited to |
| initialMaterialDisplayMode | an initial DisplayMode that this state will hold |

#### See also

| |
|---|
| [rememberAdaptiveDatePickerState](../remember-adaptive-date-picker-state.md) |
| [rememberAdaptiveDatePickerState](../remember-adaptive-date-picker-state.md) |
| [rememberAdaptiveDatePickerState](../remember-adaptive-date-picker-state.md) |

#### Throws

| | |
|---|---|
| [IllegalArgumentException](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-illegal-argument-exception/index.html) | if the initial selected date or displayed month represent a year that is out of the year range. |
| [IllegalArgumentException](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-illegal-argument-exception/index.html) | if the initial selected date or displayed month represent a year that is out of the year range. |
| [IllegalArgumentException](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-illegal-argument-exception/index.html) | if the initial selected date or displayed month represent a year out of the year range. |

## Constructors

| | |
|---|---|
| [AdaptiveDatePickerState](-adaptive-date-picker-state.md) | [common]<br>expect constructor(initialSelectedDateMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, initialDisplayedMonthMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, yearRange: [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html), initialMaterialDisplayMode: DisplayMode, initialUIKitDisplayMode: [UIKitDisplayMode](../-u-i-kit-display-mode/index.md))<br>[apple, material]<br>actual constructor(initialSelectedDateMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, initialDisplayedMonthMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, yearRange: [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html), initialMaterialDisplayMode: DisplayMode, initialUIKitDisplayMode: [UIKitDisplayMode](../-u-i-kit-display-mode/index.md)) |

## Properties

| Name | Summary |
|---|---|
| [datePickerState](date-picker-state.md) | [material]<br>val [datePickerState](date-picker-state.md): DatePickerState<br>The date picker state that this state holds. |
| [displayMode](display-mode.md) | [common, apple, material]<br>[common]<br>expect var [displayMode](display-mode.md): DisplayMode<br>[apple, material]<br>actual var [displayMode](display-mode.md): DisplayMode<br>A mutable state of DisplayMode that represents the current display mode of the UI (i.e. picker or input). |
| initialDisplayedMonthMillis | [apple, material]<br>[apple]<br>val [initialDisplayedMonthMillis]([apple]initial-displayed-month-millis.md): [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?<br>[material]<br>val [initialDisplayedMonthMillis]([material]initial-displayed-month-millis.md): [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)? |
| initialMaterialDisplayMode | [apple, material]<br>[apple]<br>val [initialMaterialDisplayMode]([apple]initial-material-display-mode.md): DisplayMode<br>[material]<br>val [initialMaterialDisplayMode]([material]initial-material-display-mode.md): DisplayMode |
| initialSelectedDateMillis | [apple, material]<br>[apple]<br>val [initialSelectedDateMillis]([apple]initial-selected-date-millis.md): [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?<br>[material]<br>val [initialSelectedDateMillis]([material]initial-selected-date-millis.md): [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)? |
| initialUIKitDisplayMode | [apple, material]<br>[apple]<br>val [initialUIKitDisplayMode]([apple]initial-u-i-kit-display-mode.md): [UIKitDisplayMode](../-u-i-kit-display-mode/index.md)<br>[material]<br>val [initialUIKitDisplayMode]([material]initial-u-i-kit-display-mode.md): [UIKitDisplayMode](../-u-i-kit-display-mode/index.md) |
| [selectedDateMillis](selected-date-millis.md) | [common, apple, material]<br>[common]<br>expect var [selectedDateMillis](selected-date-millis.md): [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?<br>[apple, material]<br>actual var [selectedDateMillis](selected-date-millis.md): [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)? |
| yearRange | [apple, material]<br>[apple]<br>val [yearRange]([apple]year-range.md): [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html)<br>[material]<br>val [yearRange]([material]year-range.md): [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html) |