//[KAdaptiveUI](../../index.md)/[io.github.tbib.kadaptiveui.date_picker](index.md)/[rememberAdaptiveDatePickerState](remember-adaptive-date-picker-state.md)

# rememberAdaptiveDatePickerState

[common]\

@Composable

fun [rememberAdaptiveDatePickerState](remember-adaptive-date-picker-state.md)(initialSelectedDateMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)? = null, initialDisplayedMonthMillis: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)? = initialSelectedDateMillis, yearRange: [IntRange](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.ranges/-int-range/index.html) = DatePickerDefaults.YearRange, initialMaterialDisplayMode: DisplayMode = DisplayMode.Picker, initialUIKitDisplayMode: [UIKitDisplayMode](-u-i-kit-display-mode/index.md) = UIKitDisplayMode.Picker): [AdaptiveDatePickerState](-adaptive-date-picker-state/index.md)