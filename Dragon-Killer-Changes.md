## Timeline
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
* Programmatically send spear to a fixed location
* Programmatically fix user's angle of sending
* Programmatically fix entry of dragon
* Programmatically fix the position of the dragon
* Prevent dragon to breath fire
* 
## Triggering Methods requirement
* Dragon Breath fire
* Decouple Camera from Player
* Do not kill on perfect hit
* 