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
```
string text = QuestionImporter.getNextQuestion();
var html = new HtmlDocument ();
html.LoadHtml (@text);
```

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using System.IO;
using HtmlAgilityPack;


/// <summary>
/// File to get question text from files or from UserPreferences if android
/// </summary>
public static class QuestionImporter  {
	//To check where questions should be imported from
	public enum ImportSettings {File,Android,Trial};
	public static ImportSettings importMode{get; set;}
	//User inputted standard for Testing
	public static int inputStandard{ get; set; }
	//User inputted chapter for Testing
	public static int inputChapter{ get; set; }
	//While Complete Testing, index of question currently being tested
	public static int questionArrIndex{ get; set; }
	//While Complete Testing, Arrays of Game screenplays based on user input and QuestionSource folder.
	static ArrayList questionArr = new ArrayList();

	static void setUserInput(){
		//Default Values
		importMode = ImportSettings.Trial;
		inputStandard = -1;
		inputChapter = -1;
		questionArrIndex = -1;
		//User Input Values
		importMode = ImportSettings.File;
		inputStandard = -1;
		inputChapter = -1;
		questionArrIndex = -1;
	}
	public static void getQuestionArray(){
		setUserInput();
		if ((inputStandard != -1)&&(inputChapter != -1)){
			string file = "QuestionSource/screenplays/standard_"+inputStandard+"/chapter_"+inputChapter+".html";
		} else if (inputStandard != -1){
			string folder = "QuestionSource/screenplays/standard_"+inputStandard+"/";
			//Go through the folder, make an array of chapter files
			//Go through each chapter files, add all html to questionArr
		} else {
//			GetFileStructure();
			string parent = "Assets/QuestionSource/screenplays/";
			//For each folder: folder+standard_i
			foreach (string folder in Directory.GetDirectories(parent)) {
				Debug.Log ("Folder"+folder);
				if (folder.Contains ("standard_")) {
					//For each file chapter_j
					foreach (string file in Directory.GetFiles(folder)) {
						Debug.Log ("File"+file);
						if ((file.Contains ("chapter_"))&&(!file.Contains ("meta"))) {
							Debug.Log ("File2"+file);
							string parentTag = System.IO.File.ReadAllText (@file);
							var html = new HtmlDocument ();
							html.LoadHtml (@parentTag);
							Debug.Log (html.DocumentNode.SelectNodes("//body")[0].OuterHtml);
							// For each questionHtml
							foreach (HtmlNode body in html.DocumentNode.SelectNodes("//body")) {
								questionArr.Add (body.OuterHtml);
							}
//							questionArr.Add ();
						}
					}
				}
			}
		}
	}
	public static string getNextQuestion(){
		if (importMode == ImportSettings.File){
			if (questionArr.Count == 0){
				getQuestionArray();
				return questionArr[0].ToString();
			} else {
				questionArrIndex ++;
				return questionArr[questionArrIndex].ToString();
			}
		} else {
			//Check for Android or editor and hence set default QuestionText
		}
		return "";
	}
}

```