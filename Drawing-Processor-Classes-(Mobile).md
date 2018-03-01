# Element Handling
* Following classes are used to handle elements in **drawing board**
## CREATE
### CreatePoint
* Possibilities of create point:-
1. On a line segment by id
2. inside/on/outside curve/polygon/circle
3. In exterior/interior of angle
4. On the intersection of 2 line segments by id.(Multiple Options)
5. On the intersection of 2 arcs by id.(Multiple Options)
6. On the intersection of line segment and arc by id.(Multiple Options)
7. On the center of circle
### CreateLine
* type : { Line, LineSegment, Ray}
* Count
* intersectionType : for Count> 1 : { Intersecting, Parallel, Non-parallel } wrt earlier all 
* Possibilities of create line:-
1. Freehand with no start or end.
2. Freehand considering intersectonType.
3. Joining 2 points(using id)
4. Freehand with given length
### CreatePolygon
* sideCount 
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