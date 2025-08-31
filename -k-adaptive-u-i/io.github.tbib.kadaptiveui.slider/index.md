//[KAdaptiveUI](../../index.md)/[io.github.tbib.kadaptiveui.slider](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [AdaptiveSliderColor](-adaptive-slider-color/index.md) | [common]<br>data class [AdaptiveSliderColor](-adaptive-slider-color/index.md)(val activeTrackColor: Color, val inactiveTrackColor: Color, val thumbColor: Color, val disabledActiveTrackColor: Color, val disabledInactiveTrackColor: Color, val disabledThumbColor: Color) |
| [AdaptiveSliderDefaults](-adaptive-slider-defaults/index.md) | [common]<br>object [AdaptiveSliderDefaults](-adaptive-slider-defaults/index.md)<br>Contains default values and helper functions for configuring the [AdaptiveSlider](-adaptive-slider.md). |

## Functions

| Name | Summary |
|---|---|
| [AdaptiveSlider](-adaptive-slider.md) | [common, apple, material]<br>[common]<br>@Composable<br>expect fun [AdaptiveSlider](-adaptive-slider.md)(modifier: Modifier = Modifier, value: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), minValue: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 0.0f, maxValue: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html) = 1.0f, colors: [AdaptiveSliderColor](-adaptive-slider-color/index.md) = AdaptiveSliderDefaults.colors(), onValueChanged: ([Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))<br>[apple, material]<br>@Composable<br>actual fun [AdaptiveSlider](-adaptive-slider.md)(modifier: Modifier, value: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), minValue: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), maxValue: [Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html), colors: [AdaptiveSliderColor](-adaptive-slider-color/index.md), onValueChanged: ([Float](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-float/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)) |