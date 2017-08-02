## Attributes
TargetType{Option,Item,Holder,HolderParent}
AttemptState{Unseen,Seen,Activated,Attempted,Checked,Corrected,Deactivated}
## Base Element
- TargetOptionChecker
- TargetItemChecker : TargetOptionCheck {Item}
## Drop Zone
- DropZoneItemChecker : TargetOptionChecker{Option}
- DropZoneHolder : TargetItemChecker{Item}
- DropZoneHolderParent : TargetItemChecker{HolderParent}
## Select Button
- SelBtnItemChecker : TargetOptionChecker{Option}
- SelBtnHolder : TargetItemChecker{Item}