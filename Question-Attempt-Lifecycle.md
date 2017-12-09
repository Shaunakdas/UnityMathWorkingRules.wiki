# Select Button
* SelBtnOptionChecker : OptionChecker
* SelBtnQuestionChecker : QuestionChecker

## After Trigger
### ``changeInputFlag()``: Trigger Point
* ``base.attemptEvent()`` :-
1. Modify ``base.ItemAttemptState`` to ``Attempted``
2. Calculate ``base.ScoreTracker`` variables : ``attemptTimestamp``, ``attemptTime``
3. Set ``QuestionChecker.optionAttemptTracker`` to current ``OptionChecker``
* Set ``userInputFlag`` based on User Selection
* Trigger ``SelBtnQuestionChecker.optionSelected()``
1. If only 1 option is supposed to be correct, trigger ``checkChildCorrect ()``. Else after user selects all multiple options, user will click ``submitBtnGO`` which will trigger ``checkChildCorrect ()``.
2. ``checkChildCorrect ()`` triggers correctionAnim