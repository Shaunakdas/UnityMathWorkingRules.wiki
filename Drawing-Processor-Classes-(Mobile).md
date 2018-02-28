# Element Handling
* Following classes are used to handle elements in **drawing board**
## CREATE
### CreatePoint
### CreateLine Joining Points
### CreateLine
* type : { Line, LineSegment, Ray}
### CreateCurve
* type : { close,open }
### CreateCircle

## DRAG
### DragDrop Letter
* type : { id, integer, prime, letters}
### DragDrop Figure
### Drag Scale
### Drag Protractor

## SELECT
### Select Point
### Select Line
* type : { Line, LineSegment, Ray}
* Count : { to handle if user wants to select matching pair }
### Select Angle
### Select Curve
### Select Region
* Notes:-
1. Will also handle SelectShape

## HIGHLIGHT
### HighlightSquare

## CUT