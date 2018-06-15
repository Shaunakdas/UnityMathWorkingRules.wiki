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
* level -> levelId
#### Triggers: 
* setDialog(MENU_PLAY)
> dialog -> MENU_PLAY
### CloseMenuPlay
#### StateChanges: 
* level -> null
#### Triggers: 
* setDialog(null)
> dialog -> null
### ExitLevel
### OpenLevel
#### Arguments: 
#### StateChanges: 
* level -> levelId
#### Triggers: 
* start(optionTime)
* start(sectionTime)
* start(levelTime)
* setDialog(MENU_PLAY)
> dialog -> MENU_PLAY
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