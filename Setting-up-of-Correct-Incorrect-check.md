## Drop Zone
### Default Drop Zone
#### DropZoneRowCell
* generateDropZoneHolderGO(parentGO,TargetTextList,idPResent) - Generates DropZoneHolder GameObjects and sets TargetTextList of DropZoneholder component
* initDropZoneTableItem(parentGO,idPresent) - Sets attributes of DropZoneItemChecker component
* addDropZoneHolder(parentGO, dropZoneHolderGO) - Adds DropZoneHolderParent component to DropZoneHolder PArent GameObject if multiple DropZoneHolder are present

#### DropZoneItemChecker
* checkDropZoneItem(text) - called by CustomDragDropItem Script.
* compositeText(text) - creates composite text by adding sibling text 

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


