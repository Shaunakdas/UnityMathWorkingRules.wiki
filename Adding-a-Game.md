## `BaseTypes`
* Pararaph
* Line
* Row
* Cell

## CheckList for New Game Testing:-
### Pre UI
* **HTML Structure**
> Add each Attribute in `AttributeManager`
```
//Scripts/ResourceManager.AttributeManager.cs
public class AttributeManager  {
  ..
  //Combination Line 
  public const string ATTR_OUTPUT_VISIBLE="outputVisible";
}
```
* **BaseElement Scripts for each new Element**:[including fields for each HTML Attribute]
```
//Scripts/Elements/LineTypes/TableLine.cs
public class TableLine : Line {
  public int TargetInt{get; set;}
  ..
}
```
* **Constructor Methods** in BaseElement with HTML Node attribute
```
//Scripts/Elements/LineTypes/TableLine.cs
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
> Initialize all classes needed with this Element
```
PrimeDivision primeDivision;
public PrimeDivisionLine(HtmlNode line_node):base(line_node){
  ..
  primeDivision = new PrimeDivision (TargetInt);
}
```
* **Adding new Element to `BaseType`**
```
//Scripts/Elements/Line.cs
public enum LineType {..,PostSubmitText,..}
```
* **Adding a block to switch statement of `BaseType.Parent`**.
```
//Scripts/Elements/Paragraph.cs
override public void parseChildNode(HtmlNode para_node){
  ..
  case "text": 
    newLine = new TextLine (line_node);
  break;
..
}
```
* **`parseChildNode(HtmlNode)`** method in each script[initializes each child nodes]
> Generally `base.parseChildNode(HtmlNode)` handles it well.
### UI
### Correct/Incorrect Checkers
### Activate Animation
### Option Trigger
### Correction Animation