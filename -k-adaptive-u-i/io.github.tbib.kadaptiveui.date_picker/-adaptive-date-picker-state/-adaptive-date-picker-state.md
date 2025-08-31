//[KAdaptiveUI](../../../index.md)/[io.github.tbib.kadaptiveui.date_picker](../index.md)/[AdaptiveDatePickerState](index.md)/[AdaptiveDatePickerState](-adaptive-date-picker-state.md)

# AdaptiveDatePickerState

[common, apple, material]\
[common]\
expect constructor(initialSelectedDateMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, initialDisplayedMonthMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, yearRange: [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html), initialMaterialDisplayMode: DisplayMode, initialUIKitDisplayMode: [UIKitDisplayMode](../-u-i-kit-display-mode/index.md))

[apple, material]\
actual constructor(initialSelectedDateMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, initialDisplayedMonthMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?, yearRange: [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html), initialMaterialDisplayMode: DisplayMode, initialUIKitDisplayMode: [UIKitDisplayMode](../-u-i-kit-display-mode/index.md))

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