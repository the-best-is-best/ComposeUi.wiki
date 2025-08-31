//[KAdaptiveUI](../../index.md)/[io.github.tbib.kadaptiveui.bottom_sheet](index.md)/[AdaptiveBottomSheet](-adaptive-bottom-sheet.md)

# AdaptiveBottomSheet

[common, apple, material]\
[common]\

@Composable

expect fun [AdaptiveBottomSheet](-adaptive-bottom-sheet.md)(onDismissRequest: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: Modifier = Modifier, adaptiveSheetState: [AdaptiveSheetState](-adaptive-sheet-state/index.md), sheetMaxWidth: Dp = BottomSheetDefaults.SheetMaxWidth, shape: Shape = BottomSheetDefaults.ExpandedShape, containerColor: Color = BottomSheetDefaults.ContainerColor, contentColor: Color = contentColorFor(containerColor), tonalElevation: Dp = 0.dp, scrimColor: Color = BottomSheetDefaults.ScrimColor, dragHandle: @Composable() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)? = { BottomSheetDefaults.DragHandle() }, contentWindowInsets: @Composable() -&gt; WindowInsets = { BottomSheetDefaults.windowInsets }, properties: ModalBottomSheetProperties = ModalBottomSheetDefaults.properties, content: @ComposableColumnScope.() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))

[apple, material]\

@Composable

actual fun [AdaptiveBottomSheet](-adaptive-bottom-sheet.md)(onDismissRequest: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), modifier: Modifier, adaptiveSheetState: [AdaptiveSheetState](-adaptive-sheet-state/index.md), sheetMaxWidth: Dp, shape: Shape, containerColor: Color, contentColor: Color, tonalElevation: Dp, scrimColor: Color, dragHandle: () -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html)?, contentWindowInsets: () -&gt; WindowInsets, properties: ModalBottomSheetProperties, content: ColumnScope.() -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html))