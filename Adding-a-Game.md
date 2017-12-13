## `BaseTypes`
* Pararaph
* Line
* Row
* Cell

## CheckList for New Game Testing:-
* HTML Structure
* List of Elements, their `BaseElement` scripts[including fields for each HTML Attribute]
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