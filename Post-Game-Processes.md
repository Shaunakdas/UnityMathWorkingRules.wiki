## `Paragraph`
### `postEntityOps()`
* `postScoreCalc()`
> Calculate attemptScore as sum of attemptScore of all its questions
* Create PostSubmitTable and set its `PostSubmitText` based on HTMl input
* Trigger `ComprehensionBody.postEntityOps()` based on button click
* Based on whether there is a next Paragraph or not, set `PostSubmitText` as "Working Rule is finished"

## `ComprehensionBody`
### `postEntityOps()`
* `postScoreCalc()`
> Calculate attemptScore as sum of attemptScore of all its questions
* `postStarCalc()`
> Calculate `attemptStar` as function of `attemptScore` and `maxScore`
* `postDiffLevelCalc()`
> Calculate `nextDiffLevel` as function of `attemptStar` and current Difficulty Level
* `setSharedPrefs()`
> Set Shared Prefs using `ScoreTracker.setSharedPrefs()` which uses `GameOutput.setSharedPrefs(*args)`

#### TODO
* Set Shared Prefs using `GameOutput.setSharedPrefs(*args)` after `postDiffLevelCalc()`