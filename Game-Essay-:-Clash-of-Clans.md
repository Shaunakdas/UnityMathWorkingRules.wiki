# Screens
## Splash Screen
### Visual
#### Background
* Black
#### Foreground
* Logo
### Audio
1. Start : 3 sec
## Loading Screen
### Visual
#### Background
* Cartoon Strip - Screenwide
#### Foreground
1. Logo with Name
2. Loading Bar with Text "Loading"
* Animation: Loading Animation
### Audio
1. Start : 1 sec
## Tutorial Screen
### Visual
#### Background
* Game Playground.Field which can be moved around. Isometric View.
#### UI
* Right ScoreBoard
1. Coin (Out of 750)
> Colour : Yellow

> Loading Bar : Straight Line
2. Elixir (Out of 750)
> Colour : Blue

> Loading Bar : Straight Line
2. Diamond (Out of 500)
> Colour : Green

> Loading Bar : Straight Line
* Left ScoreBoard : Settings
#### Foreground
##### Tutor Girl
* Image description
* Animation Sequence

No. | Title | State# | State Title | Start Buffer | Start Pos | End Pos | Time | Type
--- | --- | --- | --- | --- | --- | --- | --- | --- |
1 | Shadow | 1 | Rise | 0 | 0,0 | 1,1 | 3 | Position
_ | _ | 2 | Shaking | 3 | 1,1 | 1,1 | 15 | AngleX
2 | Girl | 1 | Rise | 2 | 0,0 | 1,1 | 5 | Position
_ | _ | 2 | Shaking | 7 | 1,1 | 1,1 | 10 | AngleX
_ | _ | 3 | Closing | _ | 1,1 | 0,0 | 5 | Position
3 | Chat Popup | 1 | Rise | 17 | Mouth | 1,1 | 9 | Scale + Position
_ | _ | 2 | Shaking | 26 | 1,1 | 1,1 | 3 | AngleX
_ | _ | 3 | Closing | _ | 1,1 | 1,1 | 3 | Scale + Position

##### Enemy
##### Tutorial Finger
* Arrow to help user click on button
* Finger gesture to help user drag or free hand click.

### Audio
#### Short Audio trigger
1. Start : 1 sec
2. Button Press
3. Tutor pop-up 0.5 sec
4. Enemy pop-up 0.5 sec
5. Chat Pop-up 0.5 sec
#### Long Audio trigger
1. During normal standing
> Content: chill music(folk) - flute,etc
2. During defending
> Content : low music and stressful tone. Lots of drums
3. During attack
> Content : high music and stressful tone. 