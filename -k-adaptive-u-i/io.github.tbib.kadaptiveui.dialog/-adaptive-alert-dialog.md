//[KAdaptiveUI](../../index.md)/[io.github.tbib.kadaptiveui.dialog](index.md)/[AdaptiveAlertDialog](-adaptive-alert-dialog.md)

# AdaptiveAlertDialog

[common, apple, material]\
[common]\

@Composable

expect fun [AdaptiveAlertDialog](-adaptive-alert-dialog.md)(onConfirm: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), onDismiss: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), confirmText: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), dismissText: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), title: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), materialConfirmButton: @Composable() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, materialDismissButton: @Composable() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, materialIcon: @Composable() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, materialTitle: @Composable() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, materialText: @Composable() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = null, shape: Shape = AlertDialogDefaults.shape, containerColor: Color = AlertDialogDefaults.containerColor, iconContentColor: Color = AlertDialogDefaults.iconContentColor, titleContentColor: Color = AlertDialogDefaults.titleContentColor, textContentColor: Color = AlertDialogDefaults.textContentColor, tonalElevation: Dp = AlertDialogDefaults.TonalElevation, iosDialogStyle: [AlertDialogIosStyle](../io.github.tbib.kadaptiveui.dialog.utils/-alert-dialog-ios-style/index.md) = AlertDialogIosStyle.Alert, iosConfirmButtonStyle: [AlertDialogIosActionStyle](../io.github.tbib.kadaptiveui.dialog.utils/-alert-dialog-ios-action-style/index.md) = AlertDialogIosActionStyle.Default, iosDismissButtonStyle: [AlertDialogIosActionStyle](../io.github.tbib.kadaptiveui.dialog.utils/-alert-dialog-ios-action-style/index.md) = AlertDialogIosActionStyle.Destructive, properties: DialogProperties = DialogProperties(), modifier: Modifier = Modifier)

[apple, material]\

@Composable

actual fun [AdaptiveAlertDialog](-adaptive-alert-dialog.md)(onConfirm: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), onDismiss: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), confirmText: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), dismissText: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), title: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), materialConfirmButton: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)?, materialDismissButton: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)?, materialIcon: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)?, materialTitle: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)?, materialText: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)?, shape: Shape, containerColor: Color, iconContentColor: Color, titleContentColor: Color, textContentColor: Color, tonalElevation: Dp, iosDialogStyle: [AlertDialogIosStyle](../io.github.tbib.kadaptiveui.dialog.utils/-alert-dialog-ios-style/index.md), iosConfirmButtonStyle: [AlertDialogIosActionStyle](../io.github.tbib.kadaptiveui.dialog.utils/-alert-dialog-ios-action-style/index.md), iosDismissButtonStyle: [AlertDialogIosActionStyle](../io.github.tbib.kadaptiveui.dialog.utils/-alert-dialog-ios-action-style/index.md), properties: DialogProperties, modifier: Modifier)

Displays an adaptive alert dialog, which is a dialog that adapts to the platform it is running on.

On iOS, it uses a native `UIAlertController` and on other platforms, it uses a material3 `AlertDialog`.

Non-iOS platforms is a shortcut for Android, Desktop, and Web.

The styling parameters are only used for non-iOS platforms.

#### Parameters

common

| | |
|---|---|
| onConfirm | Lambda that is invoked when the confirm button is clicked. If materialConfirmButton is provided, this lambda will not be used for non-iOS platforms. |
| onDismiss | Lambda that is invoked when the dismiss button is clicked. If materialDismissButton is provided, this lambda will not be used for non-iOS platforms. |
| confirmText | The text of the confirm button. if materialConfirmButton is provided, this text will not be used for non-iOS platforms. |
| dismissText | The text of the dismiss button. if materialDismissButton is provided, this text will not be used for non-iOS platforms. |
| title | The title of the dialog. if materialTitle is provided, this text will not be used for non-iOS platforms. |
| text | The text of the dialog. if materialText is provided, this text will not be used for non-iOS platforms. |
| materialConfirmButton | The composable that represents the confirm button for non-iOS platforms. If not provided, a default button with the confirm text and the onConfirm lambda will be used. |
| materialDismissButton | The composable that represents the dismiss button for non-iOS platforms. If not provided, a default button with the dismiss text and the onDismiss lambda will be used. |
| materialIcon | The composable that represents the icon of the dialog for non-iOS platforms. If not provided, no icon will be used. |
| materialTitle | The composable that represents the title of the dialog for non-iOS platforms. If not provided, a default text with the title text will be used. |
| materialText | The composable that represents the text of the dialog for non-iOS platforms. If not provided, a default text with the text text will be used. |
| shape | The shape of the dialog. |
| containerColor | The color of the dialog container. |
| iconContentColor | The color of the icon content. |
| titleContentColor | The color of the title content. |
| textContentColor | The color of the text content. |
| tonalElevation | The tonal elevation of the dialog. |
| iosDialogStyle | The style of the iOS dialog. |
| iosConfirmButtonStyle | The style of the iOS confirm button. |
| iosDismissButtonStyle | The style of the iOS dismiss button. |
| properties | The properties of the dialog. |

apple

| | |
|---|---|
| onConfirm | Lambda that is invoked when the confirm button is clicked. If materialConfirmButton is provided, this lambda will not be used for non-iOS platforms. |
| onDismiss | Lambda that is invoked when the dismiss button is clicked. If materialDismissButton is provided, this lambda will not be used for non-iOS platforms. |
| confirmText | The text of the confirm button. if materialConfirmButton is provided, this text will not be used for non-iOS platforms. |
| dismissText | The text of the dismiss button. if materialDismissButton is provided, this text will not be used for non-iOS platforms. |
| title | The title of the dialog. if materialTitle is provided, this text will not be used for non-iOS platforms. |
| text | The text of the dialog. if materialText is provided, this text will not be used for non-iOS platforms. |
| materialConfirmButton | The composable that represents the confirm button for non-iOS platforms. If not provided, a default button with the confirm text and the onConfirm lambda will be used. |
| materialDismissButton | The composable that represents the dismiss button for non-iOS platforms. If not provided, a default button with the dismiss text and the onDismiss lambda will be used. |
| materialIcon | The composable that represents the icon of the dialog for non-iOS platforms. If not provided, no icon will be used. |
| materialTitle | The composable that represents the title of the dialog for non-iOS platforms. If not provided, a default text with the title text will be used. |
| materialText | The composable that represents the text of the dialog for non-iOS platforms. If not provided, a default text with the text text will be used. |
| shape | The shape of the dialog. |
| containerColor | The color of the dialog container. |
| iconContentColor | The color of the icon content. |
| titleContentColor | The color of the title content. |
| textContentColor | The color of the text content. |
| tonalElevation | The tonal elevation of the dialog. |
| iosDialogStyle | The style of the iOS dialog. |
| iosConfirmButtonStyle | The style of the iOS confirm button. |
| iosDismissButtonStyle | The style of the iOS dismiss button. |
| properties | The properties of the dialog. |

material

| | |
|---|---|
| onConfirm | Lambda that is invoked when the confirm button is clicked. If materialConfirmButton is provided, this lambda will not be used for non-iOS platforms. |
| onDismiss | Lambda that is invoked when the dismiss button is clicked. If materialDismissButton is provided, this lambda will not be used for non-iOS platforms. |
| confirmText | The text of the confirm button. if materialConfirmButton is provided, this text will not be used for non-iOS platforms. |
| dismissText | The text of the dismiss button. if materialDismissButton is provided, this text will not be used for non-iOS platforms. |
| title | The title of the dialog. if materialTitle is provided, this text will not be used for non-iOS platforms. |
| text | The text of the dialog. if materialText is provided, this text will not be used for non-iOS platforms. |
| materialConfirmButton | The composable that represents the confirm button for non-iOS platforms. If not provided, a default button with the confirm text and the onConfirm lambda will be used. |
| materialDismissButton | The composable that represents the dismiss button for non-iOS platforms. If not provided, a default button with the dismiss text and the onDismiss lambda will be used. |
| materialIcon | The composable that represents the icon of the dialog for non-iOS platforms. If not provided, no icon will be used. |
| materialTitle | The composable that represents the title of the dialog for non-iOS platforms. If not provided, a default text with the title text will be used. |
| materialText | The composable that represents the text of the dialog for non-iOS platforms. If not provided, a default text with the text text will be used. |
| shape | The shape of the dialog. |
| containerColor | The color of the dialog container. |
| iconContentColor | The color of the icon content. |
| titleContentColor | The color of the title content. |
| textContentColor | The color of the text content. |
| tonalElevation | The tonal elevation of the dialog. |
| iosDialogStyle | The style of the iOS dialog. |
| iosConfirmButtonStyle | The style of the iOS confirm button. |
| iosDismissButtonStyle | The style of the iOS dismiss button. |
| properties | The properties of the dialog. |