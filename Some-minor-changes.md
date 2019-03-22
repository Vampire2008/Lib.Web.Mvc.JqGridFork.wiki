# Attributes `Editable` and `Sortable`

Some constructors of each attribute accepts route parameters such as `Action`, `Controller` and `Area`. If you are using ReSharper you will see that Intellisense display suggestions from you routes. This is done by additing to this parametes ReShaper Annotations.

Also in constructos of each attribute that accept only one `bool` parameter this parameter is now optional with default value `true`.
Old code:
```csharp
[JqGridColumnEditable(true)]
public string SomeProperty { get; set; }
```
New code:
```csharp
[JqGridColumnEditable]
public string SomeProperty { get; set; }
```

In other constructors `bool` parameter is removed because it is not important. If you set editable with constructor with options this is mean that you need to this propery will be editable.

# `DefaultCompatibilityMode`
In `JqGridOptions` now added static options `DefaultCompatibilityMode`. So if you are using for example in whole project only JqGrid by Guriddo you no need to set this property in each `JqGridHelper`.
By default it setted to classic JqGrid version 4.7.0.

# Pager options
In `JqGridOptions` added three properties of Pager element: `bool PagerButtons` (pgbuttons), `bool PagerInput` (pginput), `string PagerText` (pgtext). About usage of this properties please read documentation of JqGrid.

# DataTypes
For enum `JqGridDataTypes` added `Local` value from documentation of JqGrid.

# Custom navigator buttons
If you are using base Navigator buttons and Inline Navigator buttons and you are trying add custom buttons to the end using this code:
```csharp
JqGridHelper<Order> grid = new JqGridHelper<Order>(...);
grid.AddNavigatorButton(new JqGridNavigatorButtonOptions()
{
   Caption = "My button",
   OnClick = "myButtonOnClick",
   Position = JqGridNavigatorButtonPositions.Last
});
```
You will see that you button added between normal navigator buttons and inline navigator buttons. To fix this I add new property to `JqGridNavigatorButtonOptions` and `JqGridNavigatorSeparatorOptions` `AddAfterInlineNavigator`.
Now this code added button properly:
```csharp
JqGridHelper<Order> grid = new JqGridHelper<Order>(...);
grid.AddNavigatorButton(new JqGridNavigatorButtonOptions()
{
   Caption = "My button",
   OnClick = "myButtonOnClick",
   Position = JqGridNavigatorButtonPositions.Last,
   AddAfterInlineNavigator = true
});
```

# Tree grid
For support tree grid to `JqGridOptions` added new options: `int TreeRootLevel`, `enum JqGridTreeIcons TreeIcons`, `bool TreeGridBigData` (only for Guriddo JqGrid 5.3 and above) and `JqGridTreeReader TreeReader`.
For how to using please read documentation for JqGrid.