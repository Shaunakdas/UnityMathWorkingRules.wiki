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
* option
* step
* section
* 
* 
* 
## Actions
### OpenMenuPlay
#### Arguments: 
* int levelId
#### StateChanges: 
* dialog -> MENU_PLAY
* level -> levelId
#### Triggers: 
* setDialog()
### CloseMenuPlay
#### StateChanges: 
* level -> null
* dialog -> null
#### Triggers: 
* setDialog()
### ExitLevel
### OpenLevel
### ClosePause
### OpenPause
### OptionAnsweredCorrectly
### OptionAnsweredIncorrectly
### ContinueLevel
### SectionCompleted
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