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
> Inherited Fields
```
public Paragraph ParagraphRef;
public string prefabName{get; set;}
public HtmlNode htmlNode;
//Parent BaseElement
public BaseElement Parent{get; set;}
public BaseElement CurrentChild{get; set;}
/// <summary>
/// Type of interaction in current element
/// </summary>
public enum Interaction{Drag,Drop,Select,Mixed,Display,Default};
public Interaction InteractionType = Interaction.Display;

public ScoreTracker scoreTracker = new ScoreTracker();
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
* **generateElementGO(ParentGO)** : Generates the Element GameObject
1. Instantiate Gameobject based on `prefabName` set in Constructor
2. initGoProp(ElementGO)
3. each child, generateElementGO(ElementGO)
```
foreach (Row row in RowList) {
  row.generateElementGO (lineGO);
}
```
4. updateGoProp(ElementGO)
* initGoProp() : Initiates the GameObject Default properties based on its corresponding class attribute
> Setup whole Gameobject based on its fields
* updateGoProp() :  Updates the GameObject properties based on its child values
> Based on its siblings and children elements, resize and set table column sizes


***
_**First Level Testing**_: Check whether UI is created perfectly or not
***

### Correct/Incorrect Checkers
#### OptionChecker
* This class **inherits `OptionChecker`**, which will be attached to every option
```
//Scripts/Components/SelectButton/SelBtnOptionChecker.cs
public class SelBtnOptionChecker : OptionChecker {
}
```
> Inherited Fields
```
public enum AttemptState{Unseen,Seen,Activated,Attempted,Checked,Corrected,Deactivated}
//Target Text
AttemptState _itemAttemptState= AttemptState.Unseen;
public AttemptState ItemAttemptState{ 
	get { return _itemAttemptState; }
	set { _itemAttemptState = value; scoreTracker.state = value; }
}
public enum TargetType{Option,Question,Holder,HolderParent}
public TargetType ItemTargetType=TargetType.Option;

//Animation Variables
public EventDelegate nextEvent;
public GameObject TimerAnimGO = null;

//Reference Variables
public int AnalyticsId = 0;
public int siblingIndex=-1;
public BaseElement ContainerElem;
public OptionChecker ParentChecker;
public List<OptionChecker> ChildList = new List<OptionChecker>();

//Score Variables
public ScoreTracker scoreTracker = new ScoreTracker();

//AnimationManager
AnimationManager animManager;
```
* On **`Awake()`** method, set `TargetType` and `AnimationManager`
```
void Awake(){
	ItemTargetType=TargetType.Option;
	if (gameObject.GetComponent<AnimationManager> () == null)
		gameObject.AddComponent<AnimationManager> ();
	animManager = gameObject.GetComponent<AnimationManager> ();
}
```
* On **`Start()`** method, initiate Field Default Values
```
void Start () {
	idCheck = false;
	attempted = false;
}
```
* This inherits **`inputTrigger()`** method, which will be triggered whenever User interaction with Option is over. This triggers whole post Option processes.
```
public void changeInputFlag(){
  attemptEvent ();
  userInputFlag = !userInputFlag;
  (ParentChecker as SelBtnQuestionChecker).optionSelected ();
}
```
#### QuestionChecker
* This class inherits `QuestionChecker`, which will be attached to every question
```
//Scripts/Components/SelectButton/SelBtnQuestionChecker.cs
public class SelBtnQuestionChecker : QuestionChecker {
}
```
* On **`Awake()`** method, set `TargetType` and `AnimationManager`
```
void Awake(){
	ItemTargetType=TargetType.Question;
}
```
* This inherits `addToMasterLine()` method, which will be triggered whenever User interaction with Option is over. This triggers whole post Option processes.
```
public void addToMasterLine(){
  addToContainerElemList (ContainerElem);
  addToList (this, BasicGOOperation.getMasterLineRef(ContainerElem).QuestionList);
}
```
* This inherits `optionSelected()` method which is triggered from option from `inputTrigger()`
#### **`Element.generateElementGO()`** triggers 
* **`setCheckers()`** method which initiates OptionChecker and QuestionChecker classes
> Attach OptionChecker to current ElementGO
```
SelBtnOptionChecker option= _elementGO.GetComponent<SelBtnOptionChecker> ();
```
> Attach QuestionChecker to relevant parent GO
```
if (line.ElementGO.GetComponent<SelBtnQuestionChecker>() == null)
  line.ElementGO.AddComponent<SelBtnQuestionChecker>();
SelBtnQuestionChecker question = line.ElementGO.GetComponent<SelBtnQuestionChecker> ();
```
> Sets values of Fields/triggers method for OptionChecker
```
option.correctFlag = _correctBool;
```
> Sets values of Fields/triggers method for QuestionChecker
```
question.addSelectBtn (_elementGO, _correctBool);
```
> Sets reference variables of OptionChecker
```
option.addParentChecker(question); option.ContainerElem = this;
```
> Sets reference variables of QuestionChecker
```
question.ContainerElem = line;
//Add question to QuestionList of Line
question.addToMasterLine (line);
```
### Activate Animation
### Option Trigger
### Correction Animation