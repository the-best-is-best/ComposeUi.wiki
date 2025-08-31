//[KAdaptiveUI](../../../index.md)/[io.github.tbib.kadaptiveui.bottom_nav_bar](../index.md)/[AdaptiveBottomNavItemIcon](index.md)

# AdaptiveBottomNavItemIcon

data class [AdaptiveBottomNavItemIcon](index.md)(val selectedIcon: ImageVector, val unSelectedIcon: ImageVector? = null, val iconSize: Dp = 24.dp, val iosIconSelected: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), val iosIconUnselected: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)? = null, val selectedColor: Color = Color.Black, val unselectedColor: Color = Color.Black)

Represents the icon of the bottom nav item selectedIcon is used when the item is selected. unSelectedIcon is used when the item is not selected (if null, selectedIcon is iosSelectedIcon is used for both states on iOS). iosIconUnselected is used when the item is not selected on iOS (if null, iosIconSelected is used for both states on iOS platforms supporting it).

#### Parameters

common

| | |
|---|---|
| selectedIcon | The icon to use when the item is selected. |
| unSelectedIcon | The icon to use when the item is not selected. If null |
| iconSize | The size of the icon. |
| iosIconSelected | The name of the SF Symbol to use when the item is selected on iOS platforms supporting it. |
| iosIconUnselected | The name of the SF Symbol to use when the item is not selected on iOS platforms supporting it. If null, iosIconSelected is used for |
| selectedColor | The color to use when the item is selected. |
| unselectedColor | The color to use when the item is not selected. |

## Constructors

| | |
|---|---|
| [AdaptiveBottomNavItemIcon](-adaptive-bottom-nav-item-icon.md) | [common]<br>constructor(selectedIcon: ImageVector, unSelectedIcon: ImageVector? = null, iconSize: Dp = 24.dp, iosIconSelected: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html), iosIconUnselected: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)? = null, selectedColor: Color = Color.Black, unselectedColor: Color = Color.Black) |

## Properties

| Name | Summary |
|---|---|
| [iconSize](icon-size.md) | [common]<br>val [iconSize](icon-size.md): Dp |
| [iosIconSelected](ios-icon-selected.md) | [common]<br>val [iosIconSelected](ios-icon-selected.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [iosIconUnselected](ios-icon-unselected.md) | [common]<br>val [iosIconUnselected](ios-icon-unselected.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)? = null |
| [selectedColor](selected-color.md) | [common]<br>val [selectedColor](selected-color.md): Color |
| [selectedIcon](selected-icon.md) | [common]<br>val [selectedIcon](selected-icon.md): ImageVector |
| [unselectedColor](unselected-color.md) | [common]<br>val [unselectedColor](unselected-color.md): Color |
| [unSelectedIcon](un-selected-icon.md) | [common]<br>val [unSelectedIcon](un-selected-icon.md): ImageVector? = null |

## Functions

| Name | Summary |
|---|---|
| [getIosUnselectedIcon](get-ios-unselected-icon.md) | [common]<br>fun [getIosUnselectedIcon](get-ios-unselected-icon.md)(): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [getUnselectedIcon](get-unselected-icon.md) | [common]<br>fun [getUnselectedIcon](get-unselected-icon.md)(): ImageVector |