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