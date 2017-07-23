## List of Elements   

### BaseElement
* Attributes:-  
* 0.1 Paragraph : ParagraphRef
* 0.2 prefabName : string
* 0.3 Parent : BaseElement
* 0.4 ElementGO : GameObject
* 0.4 InteractionType : Interaction{Mixed,Drag,Drop,Select,Display,Default}

> HTML Attribute
* interaction : {mixed,drag,drop,select,display,default}

###  Paragraph : BaseElement
> Attributes
* 1.1 ParagraphStep : StepType {Comprehension,QuestionStep}
* 1.2 ParagraphAlign : AlignType {Vertical,Horizontal}
* 1.3 ParagraphCorrect : CorrectType {SingleCorrect,MultipleCorrect}
* 1.4 tableCol : int
* 1.5 LineList : List<Line>
* 1.6 postSubmitText : string

> HTML Attribute
* type {comprehension,question_step}
* align {horizontal,vertical}
* correctType {single_correct,multiple_correct}
* col

> Ref HTML Attribute

###  Line : BaseElement
> Attributes
* 1.1 Type : LineType {Text,PostSubmitText,IncorrectSubmitText,Table,NumberLineDrop,NumberLineDropJump, NumberLineSelect,PrimeDivision,CombinationProduct,CombinationSum,CombinationProductSum}
* 1.2 LineLocation : LocationType{Default,Top,Center,Bottom,Left,Right}
* 1.3 RowList : List<Row>

> HTML Attribute
* type {top,bottom,center,left,right}
* align {horizontal,vertical}

####  TextLine : Line
> Attributes
* 1.1 DisplayText : string

> HTML Attribute
* innerHtml

####  TableLine : Line
> Attributes
* 1.1 ColumnCount : int

> HTML Attribute
* col

####  RangeTableLine : TableLine
> Attributes
* 1.1 start : int (Default: 0)
* 1.2 end : int (Default: 1)
* 1.3 count : int (Default : end-start)
* 1.4 sortOrder : Sort{Increasing,Decreasing,Random} (Default: Increasing)
* 1.5 correctItemType : ItemType{Prime,Multiple,Factor} (Default: Prime)
* 1.6 correctTargetList : List<int>
* 1.7 eliminate : bool (Default: false)
* 1.8 correctionCount : int (Default: 1)

> HTML Attribute
* start
* end
* count
* sortOrder : {increasing,decreasing,random}
* correctItemType : {prime,multiple,factor}
* correctTarget
* eliminate
* correctionCount

####  PrimeDivisionLine : Line
> Attributes
* 1.1 TargetInt : int
* 1.2 QuotientDisplay : bool

> HTML Attribute
* target
* quotientDisplay

####  NumberLineDropLine : Line
> Attributes
* 1.1 LabelCount : int
* 1.2 DropStartIndex : int
* 1.3 DropCount : int
* 1.4 JumpSize : int
* 1.2 displayNumber : bool

> HTML Attribute
* labelCount
* dropStartIndex
* dropCount
* attrJumpSize

###  Row : BaseElement
> Attributes
* 1.1 Type : RowType {Default,DragSource,HorizontalScroll}
* 1.2 CellList : List<Cell>

> HTML Attribute
* type {drag_source_line,horizontal_scroll}

###  Cell : TableLine
> Attributes
* 1.1 Type : CellType {Text,DropZone,DropZoneRow,SelectableButton,SelectableSign,DragSource,FractionTable, ExponentTable,NumberLineLabel,NumberLineLabelAnswer}
* 1.2 CellId : string
* 1.3 CellTag : string
* 1.4 CellSeq : int(Default:0)
* 1.4 DisplayText : string
* 1.2 CellList : List<Cell>

> HTML Attribute
* type {drag_source_line,horizontal_scroll}
* id
* tag
* seq
* innerHtml


####  SelectableButtonCell : Cell
> Attributes
* 1.1 correctFlag : bool

> HTML Attribute
* answer 

####  DragSourceCell : Cell
> Attributes
* 1.1 SourceType : SeriesType{Integer,Prime}

> HTML Attribute
* answer 
