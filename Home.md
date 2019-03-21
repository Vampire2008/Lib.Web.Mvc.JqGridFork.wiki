# Welcome to the Lib.Web.Mvc.JqGridFork wiki!

I made this fork beacause original library I cannot override default values.

## Default values
For example I need that all columns must be center aligned. But some one special column must be left aligned.
So in JavaScript I wrote this to align all columns by center.
```javascript
$.jqgid.default.cmTemplate = { align: 'center' };
```

Then in model I do this to aling column by left.
```csharp
[JqGridColumnLayout(Alignment = JqGridAlignments.Left)]
public string SpecialProperty { get; set; }
```
And in original library I see that column not aligned by left.
It because generate jqgrid property values only if that not equal to default values (that are hardcoded).

So I write multiple changes to support this. My library generate jqgrid property value if it was setted.

## Constructor
Also I rewrote constructor.
Original constructor used paramaters to set options. For me it was uncomfortable. And Intellisense not work properly.
```csharp
var grid = new JqGridHelper<OrderRow>("Grid",
	caption: "Заказы",
	dataType: JqGridDataTypes.Json,
	methodType: JqGridMethodTypes.Post,
	pager: true,
	rowsList: new List<int> {2, 20, 30, 40, 50 },
	rowsNumber: 20,
	url: Url.Action("Grid"),
	editingUrl: Url.Action("Grid"),
	viewRecords: true,
	width: 1200,
	height: 300,
	compatibilityMode: JqGridCompatibilityModes.GuriddoJqGrid,
	sortingName: nameof(OrderRow.Name),
	sortingOrder: JqGridSortingOrders.Asc);
```

So I made new constructor that accept `JqGridOptions` object.
```csharp
var grid = new JqGridHelper<OrderRow>(new JqGridOptions("Grid")
{
	Caption = "Заказы",
	DataType = JqGridDataTypes.Json,
	MethodType = JqGridMethodTypes.Post,
	Pager = true,
	RowsList = new List<int> {2, 20, 30, 40, 50 },
	RowsNumber = 20,
	Url = Url.Action("Grid"),
	EditingUrl = Url.Action("Grid"),
	ViewRecords = true,
	Width = 1200,
	Height = 300,
	CompatibilityMode = JqGridCompatibilityModes.GuriddoJqGrid,
	SortingName = nameof(OrderRow.Name),
	SortingOrder = JqGridSortingOrders.Asc
});
```

## ExtendColumnOptions
Also I add new fluid method to `Grid` object `ExtendColumnOptions` that can add some options to columns that cannot add via attributes. For example EditOptionsValues for `<select>` element.

```csharp
JqGridHelper grid = new JqGridHelper<Order>(new JqGridOptions("Grid") { ... });
grid.ExtendColumnOptions(nameof(Order.ProductId), new JqGridExtendColumnModel
{
	EditOptionsValueDictionary = ViewBag.Products,
	SearchOptionsValueDictionary = ViewBag.SearchProducts
});
```