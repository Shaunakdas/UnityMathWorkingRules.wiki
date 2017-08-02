## Attributes
TargetType{Option,Item,Holder,HolderParent}
AttemptState{Unseen,Seen,Activated,Attempted,Checked,Corrected,Deactivated}
## Base Element
- TargetOptionChecker
- TargetItemChecker : TargetOptionChecker {Item}
## Drop Zone
- DropZoneItemChecker : TargetOptionChecker{Option}
- DropZoneQuestionChecker : TargetItemChecker{Question}
- DropZoneHolder : TargetItemChecker{Holder}
- DropZoneHolderParent : TargetItemChecker{HolderParent}
## Select Button
- SelBtnItemChecker : TargetOptionChecker{Option}
- SelBtnHolder : TargetItemChecker{Question}

## Usage
- Line : TargetItemChecker{Item}