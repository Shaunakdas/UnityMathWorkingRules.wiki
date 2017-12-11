## `Paragraph`
### `postEntityOps()`
* `postScoreCalc()`
* Create PostSubmitTable and set its `PostSubmitText` based on HTMl input
* Trigger `ComprehensionBody.postEntityOps()` based on button click
* Based on whether there is a next Paragraph or not, set `PostSubmitText` as "Working Rule is finished"

#### `postScoreCalc()`
* Calculate attemptScore as sum of attemptScore of all its questions

## `ComprehensionBody`
### `postEntityOps()`
* `postScoreCalc()`
> Calculate attemptScore as sum of attemptScore of all its questions
* `postStarCalc()`
> Calculate `attemptStar` as function of `attemptScore` and `maxScore`
* `postDiffLevelCalc()`
> Calculate `nextDiffLevel` as function of `attemptStar` and current Difficulty Level
* Create PostSubmitTable and set its `PostSubmitText` based on HTMl input
* Trigger `ComprehensionBody.postEntityOps()` based on button click
* Based on whether there is a next Paragraph or not, set `PostSubmitText` as "Working Rule is finished"

#### `postScoreCalc()`
* Calculate `attemptScore` as sum of `attemptScore` of all its questions
