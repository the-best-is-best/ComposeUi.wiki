//[KAdaptiveUI](../../../index.md)/[io.github.tbib.kadaptiveui.bottom_sheet](../index.md)/[AdaptiveSheetState](index.md)

# AdaptiveSheetState

[common]\
@Stable

expect class [AdaptiveSheetState](index.md)(skipPartiallyExpanded: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)? = null, density: Density, initialValue: SheetValue = SheetValue.Hidden, confirmValueChange: (SheetValue) -&gt; [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = { true }, skipHiddenState: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = false)

[apple, material]\
@Stable

actual class [AdaptiveSheetState](index.md)(skipPartiallyExpanded: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)?, density: Density, initialValue: SheetValue, confirmValueChange: (SheetValue) -&gt; [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), skipHiddenState: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html))

## Constructors

| | |
|---|---|
| [AdaptiveSheetState](-adaptive-sheet-state.md) | [common]<br>expect constructor(skipPartiallyExpanded: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)? = null, density: Density, initialValue: SheetValue = SheetValue.Hidden, confirmValueChange: (SheetValue) -&gt; [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = { true }, skipHiddenState: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = false)<br>[apple, material]<br>actual constructor(skipPartiallyExpanded: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)?, density: Density, initialValue: SheetValue, confirmValueChange: (SheetValue) -&gt; [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), skipHiddenState: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) |

## Types

| Name | Summary |
|---|---|
| [Companion](-companion/index.md) | [common, apple, material]<br>[common]<br>expect object [Companion](-companion/index.md)<br>[apple, material]<br>actual object [Companion](-companion/index.md) |

## Properties

| Name | Summary |
|---|---|
| [currentValue](current-value.md) | [common, apple, material]<br>[common]<br>expect val [currentValue](current-value.md): SheetValue<br>[apple, material]<br>actual val [currentValue](current-value.md): SheetValue |
| [isVisible](is-visible.md) | [common, apple, material]<br>[common]<br>expect val [isVisible](is-visible.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)<br>[apple, material]<br>actual val [isVisible](is-visible.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) |
| [materialSheetState](material-sheet-state.md) | [material]<br>val [materialSheetState](material-sheet-state.md): SheetState |
| [sheetValue](sheet-value.md) | [apple]<br>var [sheetValue](sheet-value.md): SheetValue |

## Functions

| Name | Summary |
|---|---|
| [hide](hide.md) | [common, apple, material]<br>[common]<br>expect suspend fun [hide](hide.md)()<br>[apple, material]<br>actual suspend fun [hide](hide.md)()<br>Hide the bottom sheet with animation and suspend until it is fully hidden or animation has been cancelled. |
| [show](show.md) | [common, apple, material]<br>[common]<br>expect suspend fun [show](show.md)()<br>[apple, material]<br>actual suspend fun [show](show.md)()<br>Expand the bottom sheet with animation and suspend until it is PartiallyExpanded if defined else Expanded. |