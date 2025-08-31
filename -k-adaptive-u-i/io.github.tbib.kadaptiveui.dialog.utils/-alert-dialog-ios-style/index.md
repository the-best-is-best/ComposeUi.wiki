//[KAdaptiveUI](../../../index.md)/[io.github.tbib.kadaptiveui.dialog.utils](../index.md)/[AlertDialogIosStyle](index.md)

# AlertDialogIosStyle

[common]\
enum [AlertDialogIosStyle](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[AlertDialogIosStyle](index.md)&gt; 

Represents the style of an iOS alert dialog.

See [UIAlertControllerStyle](https://developer.apple.com/documentation/uikit/uialertcontroller/style?language=objc)

## Entries

| | |
|---|---|
| [Alert](-alert/index.md) | [common]<br>[Alert](-alert/index.md)<br>An alert displayed modally for the app. |
| [ActionSheet](-action-sheet/index.md) | [common]<br>[ActionSheet](-action-sheet/index.md)<br>An action sheet displayed by the view controller that presented it. |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[AlertDialogIosStyle](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](-action-sheet/index.md#-372974862%2FProperties%2F-1404738584) | [common]<br>val [name](-action-sheet/index.md#-372974862%2FProperties%2F-1404738584): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](-action-sheet/index.md#-739389684%2FProperties%2F-1404738584) | [common]<br>val [ordinal](-action-sheet/index.md#-739389684%2FProperties%2F-1404738584): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [toUIAlertControllerStyle](../../io.github.tbib.kadaptiveui.dialog/-alert-dialog-manager/-companion/to-u-i-alert-controller-style.md) | [apple]<br>fun [AlertDialogIosStyle](index.md).[toUIAlertControllerStyle](../../io.github.tbib.kadaptiveui.dialog/-alert-dialog-manager/-companion/to-u-i-alert-controller-style.md)(): UIAlertControllerStyle |
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [AlertDialogIosStyle](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[AlertDialogIosStyle](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |