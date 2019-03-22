# Default values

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

# Behavior of `JsonReader` and `ParameterNames`

Now `JsonReader` and `ParamererNames` that stored in static field now used only in reading data in requests and writing data in responses. They are set to default values of JqGrid. So if you globally changing this values in JavaScript, you ara also have to change values in C# (for example in `Global.asax`).

This properties in `JqGridOptions` used to generate code. Code for this values generates only if they not equal to values in static field.

Example:
`Global.asax`:
```csharp
JqGridResponse.JsonReaded.TotalPagesCount = "pagesCount";//Default is "total"
```

Some view:
```razor
@{
   var grid = new JqGridHelper<Order>(new JqGridOptions("Grid")
   {
       JsonReader = new JqGridJsonReader() { TotalPagesCount = "pagesCount" }
   });
}
```
This will not generate code for property `jsonReader.total` because values are same.
But in this example code will be generated.
```razor
@{
   var grid = new JqGridHelper<Order>(new JqGridOptions("Grid")
   {
       JsonReader = new JqGridJsonReader() { TotalPagesCount = "pgCount" }
   });
}
```