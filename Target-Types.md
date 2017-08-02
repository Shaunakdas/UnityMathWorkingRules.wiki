## Attributes
TargetType{Option,Item,Holder,HolderParent}
AttemptState{Unseen,Seen,Activated,Attempted,Checked,Corrected,Deactivated}
## Base Element
1. **TargetOptionChecker(OptionChecker)**
- AttemptState
- EventDelegate nextEvent;
- BaseElement ContainerElement;
- GameObject TimerAnimGO = null;
- TargetType{Option,Item(Question),Holder,HolderParent}
- List<OptionChecker> ChildTargetList

2. **TargetItemChecker(QuestionChecker) : TargetOptionChecker {Item}**
- void addToMasterLine(){ getMasterLine().QuestionList.Add(this);}

## Drop Zone
1. DropZoneItemChecker(DropZoneOptionChecker) : TargetOptionChecker{Option}
2. DropZoneQuestionChecker : TargetItemChecker{Question}
3. DropZoneHolder : TargetItemChecker{Holder}
4. DropZoneHolderParent : TargetItemChecker{HolderParent}
## Select Button
1. SelBtnItemChecker(SelBtnOptionChecker) : TargetOptionChecker{Option}
2. SelBtnHolder(SelBtnQuestionChecker) : TargetItemChecker{Question}

## Usage
1. Line 
- TargetItemChecker{Item}
2. DropZoneRowCell