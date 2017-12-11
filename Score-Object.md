### `GameOutput.cs`
#### Fields
* `score` : float
* `time_taken` : float
* `correct_count` : int
* `incorrect_count` : int
* `seen` : bool
* `passed` : bool
* `failed` : bool
* 
#### Methods
* `initialize(*args)` : Initiailize scoreOutput object with all score fields
* `string outputString()` : Convert object into JSON and stringify it.
* `string setOutputPrefs()` : set `GameResult` to outputString() and `ShowResult` to 1

### `SharedPrefOrganizer.cs`
#### Methods
* `void setSharedPrefs(key,value)`
* `string getSharedPrefs(key)`