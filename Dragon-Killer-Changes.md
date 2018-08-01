## Timeline
### Button Triggers
#### Event Triggers:-
1. `GameController.GameStart` by `Dragon/GUI/Main Menu Panel/Start Button`
2. `GameController.PlayerAim` by `Dragon/GUI/Shoot Button` on Pointer Down
2. `GameController.PlayerAttack` by `Dragon/GUI/Shoot Button` on Pointer Up
### GameController.Awake()
* `InfinitySpawner spwnr = (InfinitySpawner)FindObjectOfType(typeof(InfinitySpawner));`
> We want to know how much variants of environment and randomized it. We store the random value in `iLevelVariation`
### GameController.UpdatePlayer()
```
Player = GameObject.FindGameObjectWithTag("Player");
character = Player.GetComponent<Character>();
```
> Set Character Component which holds reference to all the child component of Player Gameobject
```
CamFollow.enabled = true;
```
> Set CameraFollow singleton to enabled
```
foreach(RandomSpawner spwn in Spawner){
   spwn.enabled = false;
}
```
> Disable Dragon spawner and cloud spawner
### GameController.StartGame()
```
AdsManager.Instance.ShowBanner();
```
> Show Banner
```
PlayerPrefs.SetInt("Playing", 0);
```
> store PlayerPrefs as "Playing"
```
Time.timeScale = 1.0f;
```
> Set timescale to 1 just in case level loaded after pause
```
CamFollow.SetFollowing(true);
```
> Start Following player which is triggered with a flag and subsequently Update() method
```
character.Running(true);
```
> Start Character walking using StartRunning() method. This triggers isRunning Animation in Character and starts walking with "velocity" parameter as speed
### RandomSpawner.Start ()
* Start Spawning Recusive Method
```
[Tooltip("Object variants that will spawned")]
public GameObject[] Object;
[Tooltip("Spawn point where object spawned")]
public Transform SpawnPoint;
[Tooltip("Interval each spawn")]
public float Interval;
[Tooltip("Y offset minimum (bottom) for the object that spawned")]
public Vector2 OffsetMin;
[Tooltip("Y offset maximum (up) for the object that spawned")]
public Vector2 OffsetMax;
```
> Variables and their meaning
```
IEnumerator Spawning()
```
> Spawn randomly
### GameController.StopSpawning()
* Stop Spawning objects
### GameController.ClearGame()
* We want to clear enemies and projectiles after player resume game
### GameController.ResumeGame()
* Make enemies run after paused
### GameController.RevivePlayer()
### GameController.PlayerAim()
### GameController.PlayerAttack()
### GameController.GetLevelVariationIndex()
## Changes Tasks
* Stop User
```
GameController.Instance.Character.Running(false)
```

* Programmatically send spear to a fixed location
* Programmatically fix user's angle of sending
```
//Wait till fixed rotation is reached in Duplicating() method.
ReleaseAim()
```
* Programmatically fix entry of dragon
```
Main Camera -> Dragon Spawn Point -> Transform
```
* Programmatically fix the position of the dragon
```
Enemy.StartRunning()
Enemy.StopRunning()
```
* Prevent dragon to breath fire
* 
## Triggering Methods requirement
* Dragon Breath fire
```
//EnemyAttack
 Methods in this script is called in animation.
When the dragon ready to attack, this will start StartAttack.
After a while, the dragon launch the attack and MoveAttack will started.
If dragon is killed when getting ready to attack before it launch the attack, it will destroy it attack and cancel the attack
```
* Decouple Camera from Player
```
 GameController.Instance.CamFollow.SetFollowing(true);
```
* Do not kill on perfect hit
* Kill Dragon Animation
```
// Kill Dragons in Game Controller
public void KillDragons()
{
	GameObject[] TempStuff = GameObject.FindGameObjectsWithTag("Enemy");
	foreach (GameObject stuff in TempStuff)
	{
		stuff.GetComponent<Enemy>().WeakShooted();
	}
}
```

## Location Starter
* Dragon Spawn Point 4,1,15 To set dragon at the right screen end top.
* Cloud Spawn Point same as above.

## Location Follower
* currentGameObject
* currentGUIType
### isReachingGameobject
* bool isReachingGameobject
* Gameobject isReachingGameobjectTarget
* enum targetGUIType
* EventDelegate callback hasReachedGameobject
* void tryReachingGameobject()
* void setReachingGameobject(Gameobject _targetGo, GUIType _targetGUIType)
* void stopReachingGameobject()
### isReachingLocation
* bool isReachingLocation
* Vector3 isReachingLocationTarget
* enum targetGUIType
* EventDelegate callback hasReachedLocation
* void tryReachingLocation()
* void setReachingLocation(Gameobject _targetGo, GUIType _targetGUIType)
* void stopReachingLocation()
* 
### isFollowing
* bool isFollowingGameobject
* Gameobject isFollowingTargetGameobject
* enum targetGUIType
* void tryFollowingGameobject()
* void tryReachingGameobject()
* void setReachingGameobject(Gameobject _targetGo, GUIType _targetGUIType)
* void stopReachingGameobject()
### 