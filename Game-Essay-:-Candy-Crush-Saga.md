# Screens
## Splash Screen
### Visual
#### Background
* Color: Orange
#### Foreground
* Logo (King)
### Audio
1. None
## Loading Screen
### Visual
#### Background
* color: blue
#### Foreground
1. Logo with Name hanging from a rope
2. Loading Text
3. Pink Badge with a general fact regarding the game(Did you know?) and cartoon character.
### Audio
1. None
## Start Page
### Visual
#### Background
* Cartoon image of a mountain landscape filled with cadies
#### Foreground
1. Logo with Name
> StartAnimation: Coming down from top
2. Play Button : pink
> IdleAnimation: Size Scale (up and down)
3. Login(with fb) Button: Blue
> IdleAnimation: Size Scale (up and down)
4. Girl Cartoon at the bottom
> IdleAnimation: Hands moving
5. Settings Button 
### Audio
1. Normal music (& low)
## Tutorial Screen
### Visual
#### Background
* Home Landscape
#### Candy Board
* Translucent background : Blue
* Candy Grid
> Tutorial: required candies are given light blue background.
#### UI
* Right ScoreBoard
1. Coin (Out of 750)
> Colour : Yellow

> Loading Bar : Straight Line

#### Foreground
##### Tutor Boy
* Image description
> Boy in suit: hands fixed at one hinge, other end moving on desired points.
> White screen filter: full screen
* Animation Sequence

No. | Title | State# | State Title | Start Buffer | Start Pos | End Pos | Time | Type
--- | --- | --- | --- | --- | --- | --- | --- | --- |
1 | Boy | 1 | Arrive | 0 | 0,0 | 1,1 | 12 | Position
_ | _ | 2 | Shake | 13 | 0,0 | 1,1 | 40 | Position
_ | _ | 3 | Going back | _ | 0,0 | 1,1 | 17 | Position

##### Enemy
##### Tutorial Finger
* Arrow to help user click on button

### Audio
#### Short Audio trigger
1. Start : 1 sec
2. Button Press
3. Tutor pop-up 0.5 sec
#### Long Audio trigger
1. During normal standing
> Content: 
2. During defending
> Content : 
3. During attack
> Content : 