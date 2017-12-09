# Select Button
* SelBtnOptionChecker : OptionChecker
* SelBtnQuestionChecker : QuestionChecker

## After Trigger
### changeInputFlag(): Trigger Point
* base.attemptEvent() : 
1. Modify base.ItemAttemptState to Attempted
2. Calculate base.ScoreTracker variables : attemptTimestamp, attemptTime
3. Set QuestionChecker.optionAttemptTracker to current OptionChecker
