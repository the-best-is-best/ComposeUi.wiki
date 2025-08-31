//[KAdaptiveUI](../../index.md)/[io.github.tbib.kadaptiveui.dialog](index.md)/[AdaptiveBasicAlertDialog](-adaptive-basic-alert-dialog.md)

# AdaptiveBasicAlertDialog

[common, apple, material]\
[common]\

@Composable

expect fun [AdaptiveBasicAlertDialog](-adaptive-basic-alert-dialog.md)(onDismissRequest: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: Modifier = Modifier, iosProperties: [AlertDialogIosProperties](../io.github.tbib.kadaptiveui.dialog.utils/-alert-dialog-ios-properties/index.md) = rememberAlertDialogIosProperties(), properties: DialogProperties = DialogProperties(), materialContent: @Composable() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

[apple, material]\

@Composable

actual fun [AdaptiveBasicAlertDialog](-adaptive-basic-alert-dialog.md)(onDismissRequest: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: Modifier, iosProperties: [AlertDialogIosProperties](../io.github.tbib.kadaptiveui.dialog.utils/-alert-dialog-ios-properties/index.md), properties: DialogProperties, materialContent: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

Displays an adaptive alert dialog, which is a dialog that adapts to the platform it is running on.

On iOS, it uses a native `UIAlertController` and on other platforms, it uses a material3 `BasicAlertDialog`.

Non-iOS platforms is a shortcut for Android, Desktop, and Web.

The styling parameters are only used for non-iOS platforms.

#### Parameters

common

| | |
|---|---|
| onDismissRequest | Lambda that is invoked when the dialog is dismissed. |
| modifier | The modifier of the dialog. |
| iosProperties | The iOS properties of the dialog. This is used to configure the iOS dialog. |
| properties | The properties of the dialog. |
| materialContent | The composable that represents the confirm button for non-iOS platforms. |

apple

| | |
|---|---|
| onDismissRequest | Lambda that is invoked when the dialog is dismissed. |
| modifier | The modifier of the dialog. |
| iosProperties | The iOS properties of the dialog. This is used to configure the iOS dialog. |
| properties | The properties of the dialog. |
| materialContent | The composable that represents the confirm button for non-iOS platforms. |

material

| | |
|---|---|
| onDismissRequest | Lambda that is invoked when the dialog is dismissed. |
| modifier | The modifier of the dialog. |
| iosProperties | The iOS properties of the dialog. This is used to configure the iOS dialog. |
| properties | The properties of the dialog. |
| materialContent | The composable that represents the confirm button for non-iOS platforms. |

#### See also

| |
|---|
| [AlertDialogIosProperties](../io.github.tbib.kadaptiveui.dialog.utils/-alert-dialog-ios-properties/index.md) |
| [AlertDialogIosProperties](../io.github.tbib.kadaptiveui.dialog.utils/-alert-dialog-ios-properties/index.md) |
| [AlertDialogIosProperties](../io.github.tbib.kadaptiveui.dialog.utils/-alert-dialog-ios-properties/index.md) |