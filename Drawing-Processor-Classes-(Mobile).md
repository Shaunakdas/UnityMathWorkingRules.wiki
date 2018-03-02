# Element Handling
* Following classes are used to handle elements in **drawing board**
## CREATE
### CreatePoint
> Attributes
* type : will define the type of possibility
* targetPointList : Details of points to be generated in this diagram step
* targetElementList : Details of target Element [id,type] List
> Update to Drawing Board
* [Addition]Point Created
```
<point>
  <id>3</id>
  <title>D</title>
  <centerLocation>1,2,3</centerLocation>
</point>
```
#### Possibilities of create point:-
1. On a line segment by id
> Attributes
* type : targetLineSegment
> HTML Structure
```
<createPoint>
  <type>targetLineSegment</type>
  <targetPointList>
    <point>
      <id>3</id>
      <title>D</title>
    </point>
  </targetPointList>
  <targetElementList>
    <lineSegment>
      <id>5</id>
    </lineSegment>
  </targetElementList>
</createPoint>
```
> Update to Drawing Board
* [Addition] to AssociatedElementList of target LineSegment
```
<lineSegment>
  <id>5</id>
  ..
  <associatedElementList>
    ..
    <point><id>3</id></point>*
  </associatedElementList>
</lineSegment>
```
2. On an arc by id
> Attributes
* type : targetArc
> HTML Structure
```
<createPoint>
  <type>targetArc</type>
  <targetPointList>
    <point>
      <id>3</id>
      <title>D</title>
    </point>
  </targetPointList>
  <targetElementList>
    <arc>
      <id>4</id>
    </arc>
  </targetElementList>
</createPoint>
```
> Update to Drawing Board
* [Addition] to AssociatedElementList of target arc
```
<arc>
  <id>5</id>
  ..
  <associatedElementList>
    ..
    <point><id>3</id></point>*
  </associatedElementList>
</arc>
```
3. inside/on/outside curve/polygon/circle
> Attributes
* type : {targetCurve??|targetPolygon|targetArc}
* locationType : inside/on/outside
> HTML Structure
```
<createPoint>
  <type>targetPolygon</type>
  <targetPointList>
    <point>
      <id>3</id>
      <title>D</title>
    </point>
  </targetPointList>
  <locationType>inside</locationType>
  <targetElementList>
    <polygon>
      <id>4</id>
    </polygon>
  </targetElementList>
</createPoint>
```
> Update to Drawing Board
* [Addition] to AssociatedElementList of target polygon
```
<polygon>
  <id>5</id>
  ..
  <associatedElementList>
    ..
    <point><id>3</id></point>*
  </associatedElementList>
</polygon>
```
4. In exterior/interior of angle
> Attributes
* type : targetAngle
* locationType : interior|exterior
* 
> HTML Structure
```
<createPoint>
  <pointTitle>D</pointTitle>
  <targetPointList>
    <point>
      <id>3</id>
      <title>D</title>
    </point>
  </targetPointList>
  <locationType>interior</locationType>
  <targetElementList>
    <angleElement>
      <id>4</id>
    </angleElement>
  </targetElementList>
</createPoint>
```
> Update to Drawing Board
* [Addition] to AssociatedElementList of target LineSegment
```
<angleElement>
  <id>5</id>
  ..
  <associatedElementList>
    ..
    <point><id>3</id></point>*
  </associatedElementList>
</angleElement>
```
5. On the intersection of 2 line segments by id.(Multiple Options)
> Attributes
* type : lineSegmentListIntersection
* locationType : intersection
* 
> HTML Structure
```
<createPoint>
  <targetPointList>
    <point>
      <id>3</id>
      <title>D</title>
    </point>
  </targetPointList>
  <type>lineSegmentIntersection</type>
  <locationType>intersection</locationType>
  <targetElementList>
    <lineSegment>
      <id>4</id>
    </lineSegment>
    <lineSegment>
      <id>5</id>
    </lineSegment>
  </targetElementList>
</createPoint>
```
> Update to Drawing Board
* [Addition] to AssociatedElementList of both target LineSegments
```
<lineSegment>
  <id>5</id>
  ..
  <associatedElementList>
    ..
    <point><id>3</id></point>*
  </associatedElementList>
</lineSegment>
```
```
<lineSegment>
  <id>6</id>
  ..
  <associatedElementList>
    ..
    <point><id>4</id></point>*
  </associatedElementList>
</lineSegment>
```
6. On the intersection of 2 arcs by id.(Multiple Options)
> Attributes
* type : arcListIntersection
* locationType : intersection
* 
> HTML Structure
```
<createPoint>
  <targetPointList>
    <point>
      <id>3</id>
      <title>D</title>
    </point>
    <point>
      <id>4</id>
      <title>E</title>
    </point>
  </targetPointList>
  <type>arcListIntersection</type>
  <locationType>intersection</locationType>
  <targetElementList>
    <arc>
      <id>4</id>
    </arc>
    <arc>
      <id>5</id>
    </arc>
  </targetElementList>
</createPoint>
```
> Update to Drawing Board
* [Addition] to AssociatedElementList of both target arcs
```
<arc>
  <id>5</id>
  ..
  <associatedElementList>
    ..
    <point><id>3</id></point>*
  </associatedElementList>
</arc>
```
```
<arc>
  <id>6</id>
  ..
  <associatedElementList>
    ..
    <point><id>3</id></point>*
  </associatedElementList>
</arc>
```
7. On the intersection of line segment and arc by id.(Multiple Options)
> Attributes
* 
> HTML Structure
```
<createPoint>
  
  <targetPointList>
    <point>
      <id>3</id>
      <title>D</title>
    </point>
    <point>
      <id>4</id>
      <title>E</title>
    </point>
  </targetPointList>
  <type>arcLineSegmentIntersection</type>
  <locationType>intersection</locationType>
  <targetElementList>
    <arc>
      <id>4</id>
    </arc>
    <lineSegment>
      <id>5</id>
    </lineSegment>
  </targetElementList>
</createPoint>
```
> Update to Drawing Board
8. On the center of circle
> Attributes
* type : targetCenter
> HTML Structure
```
<createPoint>
  <type>targetCenter</type>
  <targetPointList>
    <point>
      <id>3</id>
      <title>D</title>
    </point>
  </targetPointList>
  <targetElementList>
    <arc>
      <id>5</id>
    </arc>
  </targetElementList>
</createPoint>
```
> Update to Drawing Board
### CreateLineSegment
* type : { Line, LineSegment, Ray}
* Count

* type : will define the type of possibility
* targetLineSegmentList : Details of line segments to be generated in this diagram step
* targetElementList : Details of target Element [id,type] List
> HTML structure
```
<createLineSegment>
  <type>targetLineSegment</type>
  <targetPointList>
    <point>
      <id>3</id>
      <title>D</title>
    </point>
    <point>
      <id>4</id>
      <title>E</title>
    </point>
    ..
  </targetPointList>
  <targetElementList>
    <lineSegment>
      <id>5</id>
    </lineSegment>
    ..
  </targetElementList>
</createLineSegment>
```
> Update to Drawing Board
* [Addition]Points Created
```
<point>
  <id>3</id>
  <title>D</title>
  <centerLocation>1,2,3</centerLocation>
</point>
```
```
<point>
  <id>4</id>
  <title>E</title>
  <centerLocation>4,5,6</centerLocation>
</point>
```
* [Addition]Line Segment Created
```
<lineSegment>
  <title>l</title>
  <centerLocation>0.5,1.3,5.6</centerLocation>
  <startPoint>
    <id>1</id>
  </startPoint>
  <endPoint>
    <id>3</id>
  </endPoint>
</lineSegment>
```
* Possibilities of create line:-
1. Freehand with no start or end.
* type : freehand
> HTML structure
```
<createLineSegment>
  <type>freehand</type>
</createPoint>
```
2. Freehand considering intersectonType.
* intersectionType : for Count> 1 : { intersecting|parallel|non-parallel } wrt earlier all 
* type : freehandCombination
> HTML structure
```
<createLineSegment>
  <type>freehandCombination</type>
  <count>2</count>
  <ntersectionType>intersecting</intersectionType>
</createPoint>
```
3. Joining 2 points(using id)
* type : joiningPoints
> HTML structure
```
<createLineSegment>
  <type>joiningPoints</type>
  <targetPointList>
    <point>
      <id>3</id>
    </point>
    <point>
      <id>4</id>
    </point>
    ..
  </targetPointList>
  <targetElementList>
    <lineSegment>
      <id>5</id>
    </lineSegment>
    ..
  </targetElementList>
</createLineSegment>
```
> Update to Drawing Board
* [Addition] No Points are Created
* [Addition]Line Segment Created
```
<lineSegment>
  <title>l</title>
  <startPoint>
    <id>3</id>
  </startPoint>
  <endPoint>
    <id>4</id>
  </endPoint>
</lineSegment>
```
4. Freehand with given length
* type : freehandFixedLength
* length : desired length of line segment(in cms)
```
<createLineSegment>
  <type>freehandFixedLength</type>
  <length>5</length>
  ..
</createLineSegment>
```
### CreatePolygon ??
* sideCount 
### CreateCurve ??
* type : { close,open }
### CreateCircle
* type : will define the type of possibility
* targetPointList : Details of points(center) to be generated in this diagram step
* targetArcList : Details of target Element [id,type] List
> HTML structure
```
<createCircle>
  <type>targetLineSegment</type>
  <targetPointList>
    <point>
      <id>3</id>
      <title>D</title>
    </point>
  </targetPointList>
  <targetArcList>
    <arc>
      <id>5</id>
    </arc>
    ..
  </targetArcList>
</createCircle>
```
> Update to Drawing Board
* [Addition]Point Created
```
<point>
  <id>7</id>
  <title>E</title>
  <centerLocation>4,5,6</centerLocation>
</point>
```
* [Addition]Arc Created
```
<arc>
  <title>l</title>
  <centerPoint>
    <id>7</id>
  </centerPoint>
  <centerLocation>0.5,1.3,5.6</centerLocation>
  <startAngle>
    <id>0</id>
  </startAngle>
  <endAngle>
    <id>360</id>
  </endAngle>
</arc>
```
* Possibilities:-
1. Freehand of given radius
* radius : required radius of circle
> HTML Structure
```
<createCircle>
  <type>freehandFixedRadius</type>
  <radius>5</radius>
  ..
</createCircle>
```
2. Touch starting at center(point ref by id) and radius equal to given radius
* radius : required radius of circle
> HTML Structure
```
<createCircle>
  <type>fixedCenterFixedRadius</type>
  <radius>5</radius>
  <targetPointList>
    <point>
      <id>3</id>
    </point>
  </targetPointList>
  ..
</createCircle>
```
3. Touch starting at center(point ref by id) and drag as much radius as you want
> HTML Structure
```
<createCircle>
  <type>fixedCenter</type>
  <targetPointList>
    <point>
      <id>3</id>
    </point>
  </targetPointList>
  ..
</createCircle>
```
4. Touch starting at center(point ref by id) and radius copied from earlier selection. Selection can be circle(to copy radius of circle) or a line segment(to make radius equal to its length)
> HTML Structure
```
<createCircle>
  <type>fixedCenterCopyRadius</type>
  <targetPointList>
    <point>
      <id>3</id>
    </point>
  </targetPointList>
  ..
</createCircle>
```
5. Touch starting at center(point ref by id) and cutting another line segment(ref by id)
* targetPointList : first point is referring to existing point. next 2 points are to be created on the line segment.
* targetLineSegmentList : lineSegment

> HTML Structure
```
<createCircle>
  <type>fixedCenterLineSegmentCutter</type>
  <targetPointList>
    <point>
      <id>3</id>
    </point>
    <point>
      <id>4</id>
      <title>T</title>
    </point>
    <point>
      <id>3</id>
      <title>T</title>
    </point>
  </targetPointList>
  <targetLineSegmentList>
    <lineSegment>
      <id>4</id>
    </lineSegment>
  </targetLineSegmentList>
  ..
</createCircle>
```
## DRAG
### DragDrop Letter
* type : { id, integer, prime, letters}
### DragDrop Figure
* Possibilities
1. Drag figure(ref by id in option list) and drop it at target figure(ref by id)
2. Drag figure such that point(ref by id) is near another point(ref by id)
### Drag Scale
* targetElement { circleRadius, lineLength}
* Possibilities
1. Drag Scale such that starting point(ref by id) is on target point(ref by id). Calculate Length of line segment or circle depending on targetElement.
### Drag Protractor
* Possibilities
1. Drag Scale such that center point(ref by id) of protactor is on target point(ref by id)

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
* Will need pre processing
* Possibilities
1. Highlight multiple polygons(by id)

## CUT