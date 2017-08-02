## Attributes
TargetType{Option,Item,Holder,HolderParent}
AttemptState{Unseen,Seen,Activated,Attempted,Checked,Corrected,Deactivated}
## Base Element
- TargetOptionChecker(OptionChecker)
- TargetItemChecker(QuestionChecker) : TargetOptionChecker {Item}
## Drop Zone
- DropZoneItemChecker(DropZoneOptionChecker) : TargetOptionChecker{Option}
- DropZoneQuestionChecker : TargetItemChecker{Question}
- DropZoneHolder : TargetItemChecker{Holder}
- DropZoneHolderParent : TargetItemChecker{HolderParent}
## Select Button
- SelBtnItemChecker(SelBtnOptionChecker) : TargetOptionChecker{Option}
- SelBtnHolder(SelBtnQuestionChecker) : TargetItemChecker{Question}

## Usage
- Line : TargetItemChecker{Item}