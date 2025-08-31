//[KAdaptiveUI](../../index.md)/[io.github.tbib.kadaptiveui.toggle](index.md)/[AdaptiveSwitch](-adaptive-switch.md)

# AdaptiveSwitch

[common, apple, material]\
[common]\

@Composable

expect fun [AdaptiveSwitch](-adaptive-switch.md)(modifier: Modifier = Modifier, checked: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), onCheckedChange: ([Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), androidThumbContent: @Composable() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, colors: [AdaptiveSwitchColors](-adaptive-switch-colors/index.md) = AdaptiveSwitchDefaults.colors(), isEnabled: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true, interactionSource: MutableInteractionSource = remember { MutableInteractionSource() })

[apple, material]\

@Composable

actual fun [AdaptiveSwitch](-adaptive-switch.md)(modifier: Modifier, checked: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), onCheckedChange: ([Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), androidThumbContent: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)?, colors: [AdaptiveSwitchColors](-adaptive-switch-colors/index.md), isEnabled: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), interactionSource: MutableInteractionSource)