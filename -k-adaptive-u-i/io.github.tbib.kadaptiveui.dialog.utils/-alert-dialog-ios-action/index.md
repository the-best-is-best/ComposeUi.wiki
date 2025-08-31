//[KAdaptiveUI](../../../index.md)/[io.github.tbib.kadaptiveui.dialog.utils](../index.md)/[AlertDialogIosAction](index.md)

# AlertDialogIosAction

data class [AlertDialogIosAction](index.md)(val title: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), val style: [AlertDialogIosActionStyle](../-alert-dialog-ios-action-style/index.md), val onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), val isPreferred: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = false, val enabled: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true)

Represents an action in an iOS alert dialog.

#### Parameters

common

| | |
|---|---|
| title | The title of the action. |
| style | The style of the action. |
| onClick | The lambda that is invoked when the action is clicked. |
| isPreferred | Indicates whether the action is the preferred action or not. |
| enabled | Indicates whether the action is enabled or not.<br>See [UIAlertAction](https://developer.apple.com/documentation/uikit/uialertaction?language=objc) |

## Constructors

| | |
|---|---|
| [AlertDialogIosAction](-alert-dialog-ios-action.md) | [common]<br>constructor(title: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), style: [AlertDialogIosActionStyle](../-alert-dialog-ios-action-style/index.md), onClick: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), isPreferred: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = false, enabled: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true) |

## Properties

| Name | Summary |
|---|---|
| [enabled](enabled.md) | [common]<br>val [enabled](enabled.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true |
| [isPreferred](is-preferred.md) | [common]<br>val [isPreferred](is-preferred.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = false |
| [onClick](on-click.md) | [common]<br>val [onClick](on-click.md): () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html) |
| [style](style.md) | [common]<br>val [style](style.md): [AlertDialogIosActionStyle](../-alert-dialog-ios-action-style/index.md) |
| [title](title.md) | [common]<br>val [title](title.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |

## Functions

| Name | Summary |
|---|---|
| [toUIAlertAction](../../io.github.tbib.kadaptiveui.dialog/-alert-dialog-manager/-companion/to-u-i-alert-action.md) | [apple]<br>fun [AlertDialogIosAction](index.md).[toUIAlertAction](../../io.github.tbib.kadaptiveui.dialog/-alert-dialog-manager/-companion/to-u-i-alert-action.md)(): UIAlertAction |