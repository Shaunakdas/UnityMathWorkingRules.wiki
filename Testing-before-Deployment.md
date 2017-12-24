* **Requirement**: In 'Testing' mode, User should be able to play all the games without stopping.
## QuestionImporter
* File to get question text from files or from UserPreferences if android
#### Fields
* importMode ImportSettings{File,Android,Trial}

#### Methods
* GetFileStructure()
> Go through `web_ui_math/screenplays/` and make a list of files
1. In `HTMLParserTest.cs`, refer to 
1. Once Game is finished, check what is the mode is active. 
2. If 'Testing' mode is open, then open `web_ui_math/screenplays/`
> Check for 'Testing' mode for all the following code