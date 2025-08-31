//[KAdaptiveUI](../../../index.md)/[io.github.tbib.kadaptiveui.dialog.utils](../index.md)/[AlertDialogIosActionStyle](index.md)

# AlertDialogIosActionStyle

[common]\
enum [AlertDialogIosActionStyle](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[AlertDialogIosActionStyle](index.md)&gt; 

Represents the style of an action in an iOS alert dialog.

See [UIAlertActionStyle](https://developer.apple.com/documentation/uikit/uialertaction/style-swift.property?language=objc)

## Entries

| | |
|---|---|
| [Default](-default/index.md) | [common]<br>[Default](-default/index.md)<br>Apply the default style to the action’s button. |
| [Cancel](-cancel/index.md) | [common]<br>[Cancel](-cancel/index.md)<br>Apply a style that indicates the action cancels the operation and leaves things unchanged. |
| [Destructive](-destructive/index.md) | [common]<br>[Destructive](-destructive/index.md)<br>Apply a style that indicates the action might change or delete data. |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[AlertDialogIosActionStyle](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](../-alert-dialog-ios-style/-action-sheet/index.md#-372974862%2FProperties%2F-1404738584) | [common]<br>val [name](../-alert-dialog-ios-style/-action-sheet/index.md#-372974862%2FProperties%2F-1404738584): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](../-alert-dialog-ios-style/-action-sheet/index.md#-739389684%2FProperties%2F-1404738584) | [common]<br>val [ordinal](../-alert-dialog-ios-style/-action-sheet/index.md#-739389684%2FProperties%2F-1404738584): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [AlertDialogIosActionStyle](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[AlertDialogIosActionStyle](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |