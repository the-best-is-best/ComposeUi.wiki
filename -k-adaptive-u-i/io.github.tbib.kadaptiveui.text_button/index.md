//[KAdaptiveUI](../../index.md)/[io.github.tbib.kadaptiveui.text_button](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [AdaptiveButtonDefaults](-adaptive-button-defaults/index.md) | [common]<br>object [AdaptiveButtonDefaults](-adaptive-button-defaults/index.md) |
| [AdaptiveTextButtonColors](-adaptive-text-button-colors/index.md) | [common]<br>data class [AdaptiveTextButtonColors](-adaptive-text-button-colors/index.md)(val containerColor: Color, val contentColor: Color, val disabledContainerColor: Color, val disabledContentColor: Color) |

## Functions

| Name | Summary |
|---|---|
| [AdaptiveTextButton](-adaptive-text-button.md) | [common, apple, material]<br>[common]<br>@Composable<br>expect fun [AdaptiveTextButton](-adaptive-text-button.md)(onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: Modifier = Modifier, isEnabled: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true, text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), fontSize: TextUnit = AdaptiveButtonDefaults.DefaultFontSize, shape: Shape = androidx.compose.material3.Shapes().small, colors: [AdaptiveTextButtonColors](-adaptive-text-button-colors/index.md) = AdaptiveButtonDefaults.colors(), elevation: ButtonElevation? = null, border: BorderStroke? = null, contentPadding: PaddingValues = PaddingValues())<br>[apple, material]<br>@Composable<br>actual fun [AdaptiveTextButton](-adaptive-text-button.md)(onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: Modifier, isEnabled: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), fontSize: TextUnit, shape: Shape, colors: [AdaptiveTextButtonColors](-adaptive-text-button-colors/index.md), elevation: ButtonElevation?, border: BorderStroke?, contentPadding: PaddingValues) |