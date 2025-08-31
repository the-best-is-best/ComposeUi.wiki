//[KAdaptiveUI](../../index.md)/[io.github.tbib.kadaptiveui.app_bar](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [ActionItem](-action-item/index.md) | [common]<br>data class [ActionItem](-action-item/index.md)(val androidIcon: ImageVector, val iosIconName: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), val onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), val tint: Color = Color.Black) |

## Functions

| Name | Summary |
|---|---|
| [AdaptiveAppBar](-adaptive-app-bar.md) | [common, apple, material]<br>[common]<br>@Composable<br>expect fun [AdaptiveAppBar](-adaptive-app-bar.md)(title: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), titleStyle: TextStyle = TextStyle.Default, leading: [ActionItem](-action-item/index.md)? = null, showBackIfNull: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true, onBackClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, actions: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[ActionItem](-action-item/index.md)&gt; = listOf())<br>[apple, material]<br>@Composable<br>actual fun [AdaptiveAppBar](-adaptive-app-bar.md)(title: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), titleStyle: TextStyle, leading: [ActionItem](-action-item/index.md)?, showBackIfNull: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), onBackClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)?, actions: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[ActionItem](-action-item/index.md)&gt;) |