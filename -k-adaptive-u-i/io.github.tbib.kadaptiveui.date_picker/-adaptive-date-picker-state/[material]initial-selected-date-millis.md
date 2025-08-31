//[KAdaptiveUI](../../../index.md)/[io.github.tbib.kadaptiveui.date_picker](../index.md)/[AdaptiveDatePickerState](index.md)/[[material]initialSelectedDateMillis]([material]initial-selected-date-millis.md)

# initialSelectedDateMillis

[material]\
val [initialSelectedDateMillis]([material]initial-selected-date-millis.md): [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html)?

#### Parameters

material

| | |
|---|---|
| initialSelectedDateMillis | timestamp in *UTC* milliseconds from the epoch that represents an initial selection of a date. Provide a `null` to indicate no selection. Note that the state's [selectedDateMillis](selected-date-millis.md) will provide a timestamp that represents the *start* of the day, which may be different than the provided initialSelectedDateMillis. |