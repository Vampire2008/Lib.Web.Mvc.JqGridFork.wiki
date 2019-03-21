# Usage of `ExtendColumnOptions`

This is method of `JqGridHelper` object.
```csharp
JqGridHelper ExtendColumnOptions(string columnName, JqGridExtendColumnModel extendModel)
```

`columnName` - column whose options you want to extend. If column not found it raised `KeyNotFoundException`.
`extendModel` - object with options.

`JqGridExtendColumnModel` have following properties:
 *  `object EditOptionsPostData` - the additional data which will be added to the AJAX request to get the data for the select element (if EditType is JqGridColumnEditTypes.Select).
 * `IDictionary<string, object> EditOptionsHtmlAttributes` - the dictionary where keys should be valid attributes for the element in edit mode.
 * `IDictionary<string, string> EditOptionsValueDictionary` - the dictionary which will be serialized into set of value:label pairs for select element in edit mode.
 * `IDictionary<string, object> LabelOptionsCssStyles` - the dictionary where keys should be CSS styles for the label (will be applied only if Class is null or empty string).
 * `IDictionary<string, object> LabelOptionsHtmlAttributes` - the dictionary where keys should be valid attributes for the label.
 * `IDictionary<string, string> SearchOptionsValueDictionary` - the dictionary which will be serialized into set of value:label pairs for select element in search mode.
 * `IDictionary<string, object> SearchOptionsHtmlAttributes` - the dictionary where keys should be valid attributes for the element in search mode.