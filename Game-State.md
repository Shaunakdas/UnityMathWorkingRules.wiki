## State
* screen
* action
* dialog
* level
* score,maxScore
* target
* lives
* star,maxStars
* audioOn
* musicOn
* optionTime, maxOptionTime
* sectionTime, maxSectionTime
* levelTime, maxLevelTime
* optionIndex
* stepIndex
* sectionIndex
* 
* 
* 
## Actions
### OpenMenuPlay
#### Arguments: 
* int levelId
#### StateChanges: 
* level -> levelId
#### Triggers: 
* setDialog(MENU_PLAY)
> dialog -> MENU_PLAY
### CloseMenuPlay
#### StateChanges: 
#### Triggers: 
* setLevel(null)
> level -> null
### ExitLevel
#### StateChanges: 
* score -> 0
* lives -> 0
* stars -> 0
* optionIndex -> 0
* stepIndex -> 0
* sectionIndex -> 0
#### Triggers: 
* setScreen(null)
> screen -> null
* setDialog(null)
> dialog -> null
### OpenLevel
#### Arguments: 
#### StateChanges: 
* score -> 0
* lives -> 0
* stars -> 0
* optionIndex -> 0
* stepIndex -> 0
* sectionIndex -> 0
#### Triggers: 
* resume(optionTime)
* resume(sectionTime)
* resume(levelTime)
* setScreen(LEVEL)
> screen -> LEVEL
* setDialog(null)
> dialog -> null
### OpenPause
#### StateChanges:
#### Triggers: 
* pause(optionTime)
* pause(sectionTime)
* pause(levelTime)
* setDialog(MENU_PAUSE)
> dialog -> MENU_PAUSE
### ClosePause
#### StateChanges:
#### Triggers: 
* resume(optionTime)
* resume(sectionTime)
* resume(levelTime)
* setDialog(null)
> dialog -> null
### OptionAnsweredCorrectly
#### StateChanges:
* score -> score+scoreChange
* optionIndex -> attemptedOptionIndex
#### Arguments: 
* int: attemptedOptionIndex
* vetor2: optionLocation
* int: scoreChange
> Think of method to trigger with scoreChange as argument
#### Triggers: 
* setScoreDisplay()
* animateScoreChange(scoreChange, optionLocation)
* setStar()
> set star based on score.
### OptionAnsweredIncorrectly
#### StateChanges:
* lives -> lives - livesLoss
* optionIndex -> attemptedOptionIndex
#### Arguments: 
* int: attemptedOptionIndex
* vetor2: optionLocation
* int: livesLoss
#### Triggers: 
* setScoreDisplay()
* animateScoreChange(livesLoss, optionLocation)
### ContinueLevel
#### StateChanges:
* optionIndex -> null
* optiontime -> 0
* stepIndex -> stepIndex+1
#### Triggers: 
* resume(optionTime)
### SectionCompleted
#### StateChanges:
* optiontime -> 0
* stepTime -> 0
* optionIndex -> null
* stepIndex -> null
#### Triggers: 
* pause(optionTime)
* pause(sectionTime)
### NextSection
### DisplayCorrection
### ContinueLevel
### LevelCompleted
### NextLevel
### LevelFailed
* 
## Screens
* GameMap
* Level
* MenuPlay
* MenuPause
* MenuComplete
* MenuFail
* CorrectAnimation
* IncorrectAnimation
* CorrectionAnimation
* SectionComplete

## Methods 
* bool nextStepPresent()
> return (step < Data.getSection(section).getStepCount())
* bool nextSectionPresent()
> return (section < Data.getSectionCount())
* bool levelFailed()
> lives <= 0 