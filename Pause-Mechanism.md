# Press Event
## Stopping Timers
List<UITween> ActiveTimers;
GO.GetComponentInChildren<UITween>().foreach{if(!Timer.active){ActiveTimers.Add(Timer);Timer.Pause;}}
### Animation Timer
### Question Timer
### Analytics Timer
- Not needed as onPause analytics is tracked.
# Pause Menu
## UI Design
## Resume Button
### Restarting timer
ActiveTimer.foreach(Timer.Resume)
- Animation Timer
- Question Timer
- Analytics Timer
- Not needed as onResume analytics is tracked.
## Restart
### Post Game Analytics
## Exit
## Exit the game
