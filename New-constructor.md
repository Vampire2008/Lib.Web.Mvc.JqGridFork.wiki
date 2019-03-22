# Constructor
Also I rewrote constructor.
Original constructor used parameters to set options. For me it was uncomfortable. And Intellisense not work properly.
```csharp
var grid = new JqGridHelper<OrderRow>("Grid",
	caption: "Orders",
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
	Caption = "Orders",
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