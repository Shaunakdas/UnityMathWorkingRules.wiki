* **Requirement**: In 'Testing' mode, User should be able to play all the games without stopping.
## QuestionImporter
* File to get question text from files or from UserPreferences if android
#### Fields
* importMode ImportSettings{File,Android,Trial}
* _int standardCount_
* _int[] chapterCountArray_
* int inputStandard =-1
* int inputChapter =-1
* string[] questionArr
* int questionArrIndex =-1
#### Methods
* int GetStandardsCount()
> Go through `web_ui_math/screenplays/` and get count of standard folders. Set standardCount if not already set.
* int[] GetChapterCountArray()
> Go through each `web_ui_math/screenplays/standard_<i>/` and get Array of Chapter Counts. Set chapterCountArray if not already set
* GetFileStructure()
```
GetStandardsCount()
GetChapterCountArray()
```
* setUserInput()
> Set importMode, inputStandard and inputChapter by user
* getQuestionArray()
```
setUserInput();
if ((inputStandard != -1)&&(inputChapter != -1)){
  file = "web_ui_math/screenplays/standard_"+inputStandard+"/chapter_"+inputChapter+".html";
} else if (inputStandard != -1){
  folder = "web_ui_math/screenplays/standard_"+inputStandard+"/";
  //Go through the folder, make an array of chapter files
  //Go through each chapter files, add all html to questionArr
} else {
  GetFileStructure();
  folder = "web_ui_math/screenplays/";
  //For each folder: folder+standard_i
    //For each file chapter_j
      // For each questionHtml
        questionArr += questionHtml
}
```
* string getNextQuestion()
```
if (importMode == ImportSettings.File){
  if (questionArr.count == 0){
    getQuestionArray();
  return questionArr[0];
  } else {
    questionArrIndex ++;
    return questionArr[questionArrIndex];
  }
} else {
  //Check for Android or editor and hence set default QuestionText
}
```
### `HTMLParserTest.cs` reference 
* string question_text = QuestionImporter.getNextQuestion();
### On Game Completion 
> Reload scene and start Question