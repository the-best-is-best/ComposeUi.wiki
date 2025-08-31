//[KAdaptiveUI](../../index.md)/[io.github.tbib.kadaptiveui.dialog.utils](index.md)/[rememberAlertDialogIosProperties](remember-alert-dialog-ios-properties.md)

# rememberAlertDialogIosProperties

[common]\

@Composable

fun [rememberAlertDialogIosProperties](remember-alert-dialog-ios-properties.md)(title: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;&quot;, text: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;&quot;, animated: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true, style: [AlertDialogIosStyle](-alert-dialog-ios-style/index.md) = AlertDialogIosStyle.Alert, severity: [AlertDialogIosSeverity](-alert-dialog-ios-severity/index.md) = AlertDialogIosSeverity.Default, actions: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[AlertDialogIosAction](-alert-dialog-ios-action/index.md)&gt; = listOf(), confirmButtonColor: Color? = null, cancelButtonColor: Color? = null): [AlertDialogIosProperties](-alert-dialog-ios-properties/index.md)

#### Parameters

common

| | |
|---|---|
| title | The title of the dialog |
| text | The text of the dialog |
| animated | Whether the dialog should be animated |
| style | The style of the dialog |
| severity | The severity of the dialog |
| actions | The actions of the dialog |
| confirmButtonColor | The color of the confirm button (iOS/Apple) |
| cancelButtonColor | The color of the cancel button (iOS/Apple) |