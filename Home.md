Welcome to the UnityMathWorkingRules wiki!
## Parsing HTML to create BaseElement Objects
### BaseElement
* prefabName[string] - Name of Element Prefab present in LocationManager
* Parent[BaseElement] - Reference to Parent BaseElement of current Element

### Paragraph
#### Attributes
* StepType {Comprehension,QuestionStep}
* AlignType {Vertical,Horizontal}
* CorrectType {SingleCorrect,MultipleCorrect}
* tableCol[int] - Number of columns of Table Component
* LineList[List<Line>] - List of child Line elements
#### Methods
* Paragraph(HTMLNode) - Constructor based on HTMLNode
* parseParagraph(HTMLNode) - Parse Paragraph HTMLNode to generate Line List
* populateCellTargetText() - Populate TargetText of DropZoneCell based on DragSource of same Id

### Line
#### Attributes
* LineType {Text,PostSubmitText,IncorrectSubmitText,Table,NumberLineDrop,NumberLineDropJump,NumberLineSelect,PrimeDivision,CombinationProduct,CombinationSum,CombinationProductSum}
* LocationType {Default,Top,Center,Bottom,Left,Right}
* RowList[List<Row>]
#### Methods
* Line(HTMLNode) -  Constructor based on HTMLNode
* parseLine(HTMLNode) - Parse Line HTMLNode to generate Row List
* getLineType()
* getLocationType(type[string]) - Based on Location HTML attribute value, set LocationType 

### Row
#### Attributes
* RowType {Default,DragSource,HorizontalScroll}
* RowAlign[Paragraph.AlignType]
* CellList[List<Cell>]
#### Methods
* Row(HTMLNode)
* getAlignType() - based on paragraph's align type, sets row' align type
* getRowType(type[string])
* parseRow(HTMLNode) - Parse Row HTMLNode to generate Cell List
* initDragSourceCellList(HTMLNode) - Initiates DragSource Cells through different contructor and based on start and end values

### Cell
#### Attributes
* CellType {Text,DropZone,DropZoneRow,SelectableButton,SelectableSign,DragSource,FractionTable,ExponentTable,NumberLineLabel,NumberLineLabelAnswer}
* CellID
* CellTag
* DisplayText
#### Methods
* Cell(HTMLNode)
* getAlignType() - based on paragraph's align type, sets cell's align type
* getCellType(type[string])

## Generating GameObject from BaseElement Objects
### Paragraph

### Line

### Row

### Cell



## Resizing GameObject based on its child GameObjects
### Paragraph

### Line

### Row

### Cell



## Updating GameObject based on related GameObjects 
### Paragraph

### Line

### Row

### Cell



## Setting Correct/Incorrect Checks
### Paragraph

### Line

### Row

### Cell



## Setting up Animation 