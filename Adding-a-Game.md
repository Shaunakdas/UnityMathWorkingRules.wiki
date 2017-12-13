## `BaseTypes`
* Pararaph
* Line
* Row
* Cell

## CheckList for New Game Testing:-
* HTML Structure
* List of Elements, their `BaseElement` scripts[including fields for each HTML Attribute]
* Constructor in BaseElement with HTML Node attribute
```
public TableLine(HtmlNode line_node):base(line_node){
  ..
}
```
> Set all field related to HTML attributes
```
HtmlAttribute attr_col = line_node.Attributes [AttributeManager.ATTR_COL_COUNT];
if (attr_col != null) {
  ColumnCount = int.Parse (attr_col.Value);
}
```
> Calculate all fields (based on HTML attrbite) needed for generating GameObject for this element
```
TargetInt = int.Parse(line_node.Attributes [AttributeManager.ATTR_TARGET].Value);
prefabName = LocationManager.NAME_TABLE_LINE;
```
* Adding new Element to `BaseType` 
```
//Line.cs
public enum LineType {..,PostSubmitText,..}
```
* Adding a block to switch statement of `BaseType.Parent`.
```
//Paragraph.parseChildNode()
..
case "text": 
  newLine = new TextLine (line_node);
break;
..
```
* `parseChildNode(HtmlNode)` method in each script[initializes each child nodes]
> Generally `base.parseChildNode(HtmlNode)` handles it well.
* UI
* Activate Animation
* 