# Generic Classes:-
## OptionChecker : MonoBehaviour
### Fields
* `AttemptState`: `{Unseen,Seen,Activated,Attempted,Checked,Corrected,Deactivated}`
* `TargetType`: `{Option,Question,Holder,HolderParent}`
* **Animation Variables**
1. (EventDelegate)`nextEvent`
2. (GameObject)`TimerAnimGO`
* **Reference Variables**
1. AnalyticsId
2. siblingIndex
3. ContainerElem
4. (OptionChecker) ParentChecker
5. (List<OptionChecker>) ChildList
* **Score Variables**
1. (ScoreTracker) scoreTracker
### Methods
* ``attemptEvent()`` :-
1. Modify ``base.ItemAttemptState`` to ``Attempted``
2. Calculate ``base.ScoreTracker`` variables : ``attemptTimestamp``, ``attemptTime``
3. Set ``QuestionChecker.optionAttemptTracker`` to current ``OptionChecker``

## QuestionChecker : OptionChecker

# Select Button
### SelBtnOptionChecker : OptionChecker
#### Fields
* correctFlag
* userInputFlag
* DisplayText
### SelBtnQuestionChecker : QuestionChecker
* correctCount
* depth (to display submit button in case of Multiple Correct)
## Pre Trigger
### Setup Trigger
* **Method** : ``SelectableButtonCell.updateSelectBtnGO()``
* resize button to fit with table
* Bind **Button click** with checkbox and ``SelBtnOptionChecker.changeInputFlag()``
### Add OptionChecker to QuestionChecker
* **Method** : ``SelectableButtonCell.updateItemChecker()``
* Adding SelBtnQuesChecker script to parent TableLine
* SelBtn: set fields and reference variables of current option
* SelBtn: set fields and reference variables of current question
## After Trigger
### Trigger Point
* **Method** : ``SelBtnOptionChecker.changeInputFlag()``
* ``OptionChecker.attemptEvent()``
* Set ``userInputFlag`` based on User Selection
* Trigger ``SelBtnQuestionChecker.optionSelected()``
1. If only 1 option is supposed to be correct, trigger ``checkChildCorrect ()``. Else after user selects all multiple options, user will click ``submitBtnGO`` which will trigger ``checkChildCorrect ()``.
2. ``checkChildCorrect ()`` triggers ``SelBtnQuestionChecker.correctionAnim()``

### Animation  
* **Method** : ``SelBtnQuestionChecker.correctionAnim()`` 
* check whether correction is needed and based on that all animation of ``SelBtnOptionChecker``s will be triggered.
1. Through ``base.correctionAnim()``, modify ``base.ItemAttemptState`` to ``Corrected``
2. _For each_ ``SelBtnOptionChecker`` in ``SelBtnQuestionChecker.ChildList``
> option.attemptEvent()

> For Last option, set nextEvent as SelBtnQuestionChecker.nextEvent

> based on option.userInputFlag and option.corectFlag, decide which animation is needed.

> Calculate quesCorrect Flag based on each optionCorrect Flag

3. Based on `quesCorrect` flag, create `ScoreManager.Result` and assign that to `notifyManager()`

### Score Calculation
* **Method** : `QuestionChecker.notifyManager`
* If Correctly answered, add all `option.scoreTracker.attemptScore` to calculate `self.scoreTracker.attemptScore`. Trigger `scoreTracker.notifyManager(ParagraphRef, _result)`


# Drag Drop 
## Structure:-
* DropZoneHolderParent - For Number Line, where we can drop in multiple DropZoneHolder
* DropZoneHolder - For question with array of correct answers like [1,12,135]
* DropZoneQuestionChecker - For Single number answer like 1 or 12 or 134
* DropZoneOptionChecker - For Single DropZone(digit) of answer.

### DropZoneOptionChecker : OptionChecker
#### Fields
* (BaseElement) element
* idCheck `To be checked by id or number`
* filledText `text content of dropped cell`
* attempted

### DropZoneQuestionChecker : QuestionChecker

### DropZoneHolder : QuestionChecker
#### Fields
* idCheck `To be checked by id or number`
* multipleHolderCheck ``
* (GameObject) holderListParentGO
* (List<string>) TargetTextList `Answer Text List`
* (int) TargetPending `how many questions pending`

### DropZoneHolderParent : QuestionChecker 
#### Fields
* (List<GameObject>) dropZoneHolderList `Drop Zone Holder List`

## After Trigger
### Trigger Point
* **Method** : `DropZoneOptionChecker.checkDropZoneItem`
* Check if the drop zone has already been attempted (in the event of corrction, we dont want to recheck the corrected item again)
* ``OptionChecker.attemptEvent()``
* Set ``attempted`` to true, `filledText` based on `dragSourceCell` content
* Check if answer is correct by triggering `DropZoneQuestionChecker.checkDropZoneItem()` which in turn triggers `DropZoneHolder.checkDropZoneItem(currentDropZoneQuestionChecker)`. Contents of the method:-
1. Complex logic of calculating correct answer.
* Based on correc/incorrect answer Animation is triggered

### Animation
* **Correct Anim**:-
1. Trigger `base.correctAnim()`
2. Triggers `DropZoneQuestionChecker.notifyManager()`
> Checks for unactivated DropZoneOptionChecker. If none is left and triggering option was correctly answered, Add all `option.scoreTracker.attemptScore`, then trigger `scoreTracker.notifyManager (ContainerElem.ParagraphRef, _result)`
3. Triggers correct animation

* **Incorrect Anim**:-
1. Trigger `base.incorrectAnim()`
2. Triggers `DropZoneQuestionChecker.notifyManager()`
> Trigger `scoreTracker.notifyManager (ContainerElem.ParagraphRef, _result)`
3. Triggers incorrect animation with nextEvent set as `correctionAnim()`

* **Correction Anim**
1. Trigger `base.correctionAnim ()`
2. Trigger `DropZoneQuestionChecker.correctionAnim()`
> Go through list of all Pending Activated Options, trigger autoCorrectionAnim with nextEvent as next Pending Activated Option autoCorrectionAnim()

* **AutoCorrection Anim**
1. Trigger `base.correctionAnim()`
2. Trigger `DropZoneQuestionChecker.autoCorrectionAnim(this)` which will trigger `DropZoneHolder.autoCorrectionAnim(this)`
> Find correct Drag Item(DragSourceCell) through findCorrectDragItem(option,question)

> Drag Correct DragSourceCell to dropZoneHolder using DragSourceCell.dragToDropZone