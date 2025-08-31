//[KAdaptiveUI](../../index.md)/[io.github.tbib.kadaptiveui.time_picker](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [AdaptiveTimePickerState](-adaptive-time-picker-state/index.md) | [common, apple, material]<br>[common]<br>@Stable<br>expect class [AdaptiveTimePickerState](-adaptive-time-picker-state/index.md)(initialHour: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), initialMinute: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), is24Hour: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html))<br>[apple, material]<br>@Stable<br>actual class [AdaptiveTimePickerState](-adaptive-time-picker-state/index.md)(initialHour: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), initialMinute: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), is24Hour: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html))<br>A class to handle state changes in a TimePicker |
| [TimePickerManager](-time-picker-manager/index.md) | [apple]<br>class [TimePickerManager](-time-picker-manager/index.md) |

## Functions

| Name | Summary |
|---|---|
| [AdaptiveTimePicker](-adaptive-time-picker.md) | [common, apple, material]<br>[common]<br>@Composable<br>expect fun [AdaptiveTimePicker](-adaptive-time-picker.md)(state: [AdaptiveTimePickerState](-adaptive-time-picker-state/index.md), modifier: Modifier = Modifier, colors: TimePickerColors = TimePickerDefaults.colors(), layoutType: TimePickerLayoutType = TimePickerDefaults.layoutType())<br>[apple, material]<br>@Composable<br>actual fun [AdaptiveTimePicker](-adaptive-time-picker.md)(state: [AdaptiveTimePickerState](-adaptive-time-picker-state/index.md), modifier: Modifier, colors: TimePickerColors, layoutType: TimePickerLayoutType) |
| [rememberAdaptiveTimePickerState](remember-adaptive-time-picker-state.md) | [common]<br>@Composable<br>fun [rememberAdaptiveTimePickerState](remember-adaptive-time-picker-state.md)(initialHour: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 0, initialMinute: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 0, is24Hour: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = false): [AdaptiveTimePickerState](-adaptive-time-picker-state/index.md) |