## `BaseTypes`
* Pararaph
* Line
* Row
* Cell

## CheckList for New Game Testing:-
* HTML Structure
* List of Elements, their `BaseElement` scripts[including fields for each HTML Attribute]
* Adding new Element to `BaseType` 
> Eg. new type of `Line` Element to `Line.LineType` enums
* Adding a statement to switch statement of `BaseType.Parent`.
 ```
case "text": 
  newLine = new TextLine (line_node);
break;
```
* `parseChildNode(HtmlNode)` method in each script
* HTML Parsing from 
* UI
* Activate Animation
* 