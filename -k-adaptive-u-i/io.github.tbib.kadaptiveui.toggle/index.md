//[KAdaptiveUI](../../index.md)/[io.github.tbib.kadaptiveui.toggle](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [AdaptiveSwitchColors](-adaptive-switch-colors/index.md) | [common]<br>data class [AdaptiveSwitchColors](-adaptive-switch-colors/index.md)(val thumbColor: Color, val trackColorChecked: Color, val trackColorUnchecked: Color) |
| [AdaptiveSwitchDefaults](-adaptive-switch-defaults/index.md) | [common]<br>object [AdaptiveSwitchDefaults](-adaptive-switch-defaults/index.md) |

## Functions

| Name | Summary |
|---|---|
| [AdaptiveSwitch](-adaptive-switch.md) | [common, apple, material]<br>[common]<br>@Composable<br>expect fun [AdaptiveSwitch](-adaptive-switch.md)(modifier: Modifier = Modifier, checked: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), onCheckedChange: ([Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), androidThumbContent: @Composable() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, colors: [AdaptiveSwitchColors](-adaptive-switch-colors/index.md) = AdaptiveSwitchDefaults.colors(), isEnabled: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true, interactionSource: MutableInteractionSource = remember { MutableInteractionSource() })<br>[apple, material]<br>@Composable<br>actual fun [AdaptiveSwitch](-adaptive-switch.md)(modifier: Modifier, checked: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), onCheckedChange: ([Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), androidThumbContent: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)?, colors: [AdaptiveSwitchColors](-adaptive-switch-colors/index.md), isEnabled: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), interactionSource: MutableInteractionSource) |