//[KAdaptiveUI](../../index.md)/[io.github.tbib.kadaptiveui.date_picker](index.md)/[AdaptiveDatePicker](-adaptive-date-picker.md)

# AdaptiveDatePicker

[common, apple, material]\
[common]\

@Composable

expect fun [AdaptiveDatePicker](-adaptive-date-picker.md)(state: [AdaptiveDatePickerState](-adaptive-date-picker-state/index.md), modifier: Modifier = Modifier, dateFormatter: DatePickerFormatter = remember { DatePickerDefaults.dateFormatter() }, title: @Composable() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, headline: @Composable() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, showModeToggle: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true, colors: DatePickerColors = DatePickerDefaults.colors())

[apple, material]\

@Composable

actual fun [AdaptiveDatePicker](-adaptive-date-picker.md)(state: [AdaptiveDatePickerState](-adaptive-date-picker-state/index.md), modifier: Modifier, dateFormatter: DatePickerFormatter, title: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)?, headline: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)?, showModeToggle: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), colors: DatePickerColors)