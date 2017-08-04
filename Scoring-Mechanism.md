## Max Score per working rule: 
Every topic is to be mapped to Kumon Level. Let's say topic's Kumon level is Level 6 then the max score of the working rule will be 6000.

### Code
- Source: HTML Attribute of Body "maxTotalScore"
- Store: ScoreCalculator.MaxTotalScore,Body.ScoreTracker.maxItemScore
- Setter: Body.ScoreTracker(After parseChildNode)
- Getter: ScoreManager,Body.ScoreTracker

## Time Calculations
### Grace Time
Will be provided by Backend for DragDrop

#### Code
- Source: HTML Attribute of Body "dragGraceTime"
- Store: ScoreCalculator.DragGraceTime
- Setter/Getter: ScoreManager

### Ideal time
Will be calculated based on first 10 intelligent user attempts. For every question, minimum of the time range we will take as value.

#### Code
1. **Ideal time per Question**
- Source: HTML Attribute(idealQuesTime) {Array/Avg}
- Store: QuestionChecker.ScoreTracker.idealQuesTime
- Setter: Cell/Line
- Getter: QuestionChecker

2. **Ideal time per Option**
- Source: HTML Attribute(idealOptionTime){Array/Avg}
- Store: OptionChecker.ScoreTracker.idealOptionTime
- Setter: Cell/Line
- Getter: OptionChecker

### Maximum Time
Will be calculated based on first 10 good user attempt. For every question. maximum of the time range we will take as this value

#### Code
1. **Maximum time per Question**
- Source: HTML Attribute(maxQuesTime){Array/Avg}
- Store: QuestionChecker.ScoreTracker.maxQuesTime
- Setter: Cell/Line
- Getter: QuestionChecker

2. **Maximum time per Option**
- Source: HTML Attribute(maxOptionTime){Array/Avg}
- Store: OptionChecker.ScoreTracker.maxOptionTime
- Setter: Cell/Line
- Getter: OptionChecker
## Max Score per action: 
In a single working rule, the user will be awarded score per every correct answer. 6X4 = _ _. The user will get a score for dragging both 2 and 4 and then the user will get the correct score. If the user only gets one of the 2 options correct. The user gets half of the score.
1. In a single working rule, the user will be awarded score per every correct answer. 6X4 = _ _. The user will get a score for dragging both 2 and 4 and then the user will get the correct score. 
2. As difficulty levels increase in a working rule, only question-steps in the working rule which are calculation heavy will have more weightage(1.5).
3. **Max Score Per Action**: max_score_action. 
(No. of Calc-light actions)(max_score_action) + (No. of Calc-heavy actions)(1.5)(max_score_action) = max_score_rule 


### Action Score variables: 
score calculated based on following variables
- 4a. max_score_action
- 4b. user time taken
- 4c. Ideal time
- 4d. Maximum time

### Action Score breakup
- 0-4c: 4a score
- 4c-4d: 4a-(4a/3) score
- 4d+:0 score {system fills the answer automatically.}


### Code
1. **Max Score per Paragraph**
- Formula: maxTotalScore/ParaList.Count, minTotalScore/ParaList.Count
- Source: 
- Store: Paragraph.ScoreTracker.MaxParaScore,MinParaScore
- Setter: Paragraph(setupScoreRefs())
- Getter: Paragraph.ScoreTracker
2. **Score Weightage Per Question**
- Source: HTML Attribute(scoreWeightage=1){Array/Avg}
- Store: QuestionChecker.ScoreTracker.ScoreWeightage
- Setter: Cell/Line
- Getter: QuestionChecker
3. **Max Score per Question**
- Formula: (ScoreWeightage)*MaxParaScore/(Sum of Score Weightages of all questions)
- Source: 
- Store: QuestionChecker.ScoreTracker.MaxQuesScore,MinQuesScore
- Setter: QuestionChecker(seupScoreRefs())
- Getter: QuestionChecker
4. **Max Score per Option**
- Formula: MaxQuesScore/ChildList.Count,MinQuesScore/QuestionList.Count
- Source: 
- Store: OptionChecker.ScoreTracker.MaxOptionScore,MinOptionScore
- Setter: OptionChecker(seupScoreRefs())
- Getter: OptionChecker
5. **Time Taken Per Option**
- Variables:OptionChecker.ScoreTracker.startTimestamp,attemptTimestamp
- Store: OptionChecker.ScoreTracker.AttemptTime
- Setter: QuestionChecker.activateAnim() sets startTimeStamp. Every Attempted Option sets attemptTimestamp anmd calls QuestionChecker.optionAttempted() and check whether it should continue or not. Every deactivated option calls QuestionChecker.optionDeactivated() and hence resets startTimestamp of all unattempted options.
- Getter: OptionChecker
6. **Time Taken Per Question**
- Variables:startTimestamp(set at ActivateAnim),attemptTimestamp(set at deactivateAnim)
- Store: QuestionChecker.ScoreTracker.AttemptTime
- Setter: at deactivation, add attemptTime of Attempted Option in ChildList
- Getter: QuestionChecker
7. **Incorrect Answer**
- Submit: ScoreDisplayManager.updateLives()
8. **Timeout**
- Variables:startTimestamp,startTimestamp+maxQuesTime; Check at each Update()
8. **Correct Answer: AttemptScore(Option)**
- Formula: ScoreCalculator.correctScoreFormula(AttemptTime,maxOptionTime,minOptionTime,maxOptionScore, minOptionScore)
- Store: OptionChecker.ScoreTracker.AttemptScore
- Setter: At every attempt, change the state and calculate score based on ScoreCalculator Formula.
- Getter: OptionChecker
9. **Correct Answer: AttemptScore(Question)**
- Formula: Check for LastAttempt() and add call ScoreManager to increase score which is sum of AttemptScore of all attempted ChildList
- Submit: ScoreDisplayManager.updateScore()
- Store: QuestionChecker.ScoreTracker.AttemptScore
- Setter: QuestionChecker.ScoreTracker (calls ScoreCalculator)
- Getter: QuestionChecker
10. **Question Attempt List**
- Store: Body.QuestionScoreList
## Rule Star Calculation:
After each attempt of working rule game, the user will be provided stars out of 3 stars. This will be calculated based on user score. (User score/maximum score) in the following range
- 0-50:1
- 50-80:2
- 80+:3

### Code
- Store: ScoreDisplayManager.resultStar
- Setter/Getter: ScoreManager

## Next Difficulty Level 
Based on this number of stars, next difficulty level is decided.

### Code
- Variables: currentDifficultyLevel
- Source: HTML Attribute(difficultyLevel)
- Store: ScoreDisplayManager.nextDifficultyLevel
- Setter/Getter: ScoreManager


