//[KAdaptiveUI](../../../index.md)/[io.github.tbib.kadaptiveui.time_picker](../index.md)/[AdaptiveTimePickerState](index.md)

# AdaptiveTimePickerState

@Stable

@Stable

@Stable

expect class [AdaptiveTimePickerState](index.md)(initialHour: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), initialMinute: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), is24Hour: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html))

@Stable

@Stable

@Stable

actual class [AdaptiveTimePickerState](index.md)(initialHour: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), initialMinute: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), is24Hour: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html))

@Stable

@Stable

@Stable

actual class [AdaptiveTimePickerState](index.md)(initialHour: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), initialMinute: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), is24Hour: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html))

A class to handle state changes in a TimePicker

A class to handle state changes in a TimePicker

A class to handle state changes in a TimePicker

#### Parameters

common

| | |
|---|---|
| initialHour | starting hour for this state, will be displayed in the time picker when launched Ranges from 0 to 23 |
| initialMinute | starting minute for this state, will be displayed in the time picker when launched. Ranges from 0 to 59 |
| is24Hour | The format for this time picker `false` for 12 hour format with an AM/PM toggle or `true` for 24 hour format without toggle. |

apple

| | |
|---|---|
| initialHour | starting hour for this state, will be displayed in the time picker when launched Ranges from 0 to 23 |
| initialMinute | starting minute for this state, will be displayed in the time picker when launched. Ranges from 0 to 59 |
| is24Hour | The format for this time picker `false` for 12 hour format with an AM/PM toggle or `true` for 24 hour format without toggle. |

material

| | |
|---|---|
| initialHour | starting hour for this state, will be displayed in the time picker when launched Ranges from 0 to 23 |
| initialMinute | starting minute for this state, will be displayed in the time picker when launched. Ranges from 0 to 59 |
| is24Hour | The format for this time picker `false` for 12 hour format with an AM/PM toggle or `true` for 24 hour format without toggle. |

#### Samples

androidx.compose.material3.samples.TimePickerSampleandroidx.compose.material3.samples.TimePickerSampleandroidx.compose.material3.samples.TimePickerSample

## Constructors

| | |
|---|---|
| [AdaptiveTimePickerState](-adaptive-time-picker-state.md) | [common]<br>expect constructor(initialHour: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), initialMinute: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), is24Hour: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html))<br>[apple, material]<br>actual constructor(initialHour: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), initialMinute: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), is24Hour: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) |

## Types

| Name | Summary |
|---|---|
| [Companion](-companion/index.md) | [common, apple, material]<br>[common]<br>expect object [Companion](-companion/index.md)<br>[apple, material]<br>actual object [Companion](-companion/index.md) |

## Properties

| Name | Summary |
|---|---|
| [hour](hour.md) | [common, apple, material]<br>[common]<br>expect val [hour](hour.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html)<br>[apple, material]<br>actual val [hour](hour.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |
| [is24hour](is24hour.md) | [common, apple, material]<br>[common]<br>expect val [is24hour](is24hour.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)<br>[apple, material]<br>actual val [is24hour](is24hour.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) |
| [minute](minute.md) | [common, apple, material]<br>[common]<br>expect val [minute](minute.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html)<br>[apple, material]<br>actual val [minute](minute.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |