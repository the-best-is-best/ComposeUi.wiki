//[KAdaptiveUI](../../../index.md)/[io.github.tbib.kadaptiveui.dialog.utils](../index.md)/[AlertDialogIosSeverity](index.md)

# AlertDialogIosSeverity

[common]\
enum [AlertDialogIosSeverity](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[AlertDialogIosSeverity](index.md)&gt; 

This enumeration defines the severity options used by the severity property of `UIAlertController`. In apps built with Mac Catalyst, the severity determines the style of the presented alert. A `UIAlertControllerSeverityCritical` alert appears with a caution icon, and an alert with a `UIAlertControllerSeverityDefault` severity doesn’t. UIKit ignores the alert severity on iOS.

You should only use the UIAlertControllerSeverityCritical severity if an alert truly requires special attention from the user. For more information, see the [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/macos/windows-and-views/alerts/) on alerts

See [UIAlertControllerSeverity](https://developer.apple.com/documentation/uikit/uialertcontrollerseverity?language=objc)

## Entries

| | |
|---|---|
| [Default](-default/index.md) | [common]<br>[Default](-default/index.md)<br>Indicates that the system should present the alert using the standard alert style. |
| [Critical](-critical/index.md) | [common]<br>[Critical](-critical/index.md)<br>Indicates that the system should present the alert using the critical, or caution, style. |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[AlertDialogIosSeverity](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](../-alert-dialog-ios-style/-action-sheet/index.md#-372974862%2FProperties%2F-1404738584) | [common]<br>val [name](../-alert-dialog-ios-style/-action-sheet/index.md#-372974862%2FProperties%2F-1404738584): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](../-alert-dialog-ios-style/-action-sheet/index.md#-739389684%2FProperties%2F-1404738584) | [common]<br>val [ordinal](../-alert-dialog-ios-style/-action-sheet/index.md#-739389684%2FProperties%2F-1404738584): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [AlertDialogIosSeverity](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[AlertDialogIosSeverity](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |