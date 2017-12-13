# Animation Component
* After all the objects are created, all the elements are hidden and displayed with animation. Thats why following is the order:-
```
if (ParagraphStep == Paragraph.StepType.QuestionStep) {
	hideElementGO ();
	displayElementGO ();
}
```
### Paragraph

    override public void hideElementGO(){
		BasicGOOperation.hideElementGO (ElementGO);
	}
	override public void displayElementGO(){
		BasicGOOperation.displayElementGO (ElementGO);
		for (int i = 0; i < LineList.Count; i++) {
			LineList[i].hideElementGO ();
		}
		LineList[0].displayElementGO ();
	}

### Line
    override public void hideElementGO(){
		BasicGOOperation.hideElementGO (ElementGO);
	}
	override public void displayElementGO(){
		Parent.setCurrentChild (this);

		//Setting Next Event Delegate
		EventDelegate nextEvent = new EventDelegate (ParagraphRef.finishQuestionStep);
		if (!lastSibling()) {
			nextEvent = new EventDelegate (ParagraphRef.LineList [siblingIndex () + 1].displayElementGO);
		}
		Debug.Log ("NEXT EVENT"+ElementGO.name+this.siblingIndex ().ToString()+this.lastSibling().ToString());
		if (nextEvent.target != null) {
			Debug.Log (nextEvent.target.name);
		}

		//Check for Interaction elements in Line ElementGO
		if (ElementGO.GetComponentsInChildren<TargetItemChecker>().Length > 0) {
			//checking for TargetItemHolder
			Debug.Log ("Element Display Anim:Checking for Target Item Checker");
			displayDragSourceLine ();
			BasicGOOperation.displayElementGOAnim (ElementGO,null);
			activateItemCheckerListAnim (nextEvent);

		
		} else if (BasicGOOperation.getFirstButton(ElementGO)!=null) {
			//checking for UIButton
			Debug.Log ("Element Display Anim:Checking for UIButton");
			UIButton btn = BasicGOOperation.getFirstButton (ElementGO);
			EventDelegate.Set (btn.onClick, nextEvent);

		} else if ((this.Type == LineType.Table)&&(ParagraphRef.DragSourceTableList.Contains(this as TableLine))) {
			//Checking for DragSourceLine Table
			Debug.Log ("Element Display Anim:Checking for DragSourceLine Table");
			nextEvent.Execute ();
		} else {
			Debug.Log ("Element Display Anim: No Interaction Element is present");
			//If no interaction element is present
			BasicGOOperation.displayElementGOAnim (ElementGO, nextEvent);
		}
	}