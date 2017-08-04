## Drop Zone
### Default Drop Zone
#### DropZoneRowCell
* generateElementGO(ParentGO) - calls generateDropZoneHolderGO
* generateDropZoneHolderGO(parentGO,TargetTextList,idPResent) - Inits DropZoneHolder GameObjects and sets TargetTextList of DropZoneholder component
* initDropZoneTableItem(parentGO,idPresent) - Sets attributes of DropZoneItemChecker component
* addDropZoneHolder(parentGO, dropZoneHolderGO) - Adds DropZoneHolderParent component to DropZoneHolder PArent GameObject if multiple DropZoneHolder are present
* void generateDropZoneQuestionList
* int dropZoneIdOptionLength
* int dropZoneValueOptionLength
* initDropZoneHolder
* initDropZoneQuestion
* initDropZoneOption

#### DropZoneOptionChecker
* checkDropZoneItem(text) - called by CustomDragDropItem Script.
* compositeText(text) - creates composite text by adding sibling text 

#### DropZoneQuestionChecker

#### DropZoneHolder
* checkDropZoneItem(text) - called by DropZoneItemChecker.checkDropZoneItem Script.
* checkCompositeText(text)

#### DropZoneHolderParent
* dropEvent(text) - called by DropZoneHolder.checkDropZoneItem Script.
* searchCorrectHolder - called if multiple DropZoneHolder present.

## Selectable Button
* updateItemChecker(ElementGO,CorrectBool,LineElementGO) - add SelBtnHolder Component to LineElement and add current Slect Button to SelectButtonList of SelBtnHolder component.

## Combination


***


