## List of Elements
## Primary Elements
* [Point](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Primary-Element-Classes-(Preprocessing)#point--diagramelement)
* [Line Segment](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Primary-Element-Classes-(Preprocessing)#line-segment--diagramelement)
* [ArrowHead](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Primary-Element-Classes-(Preprocessing)#arrowhead--diagramelement)
* [Ray](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Primary-Element-Classes-(Preprocessing)#ray--linesegment) ?
* [Line](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Primary-Element-Classes-(Preprocessing)#line--ray) ?
* [Intersecting Lines](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Primary-Element-Classes-(Preprocessing)#intersecting-lines--diagramelement) Secondary
* [Arc](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Primary-Element-Classes-(Preprocessing)#arc--diagramelement)
* [AngleMarker](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Primary-Element-Classes-(Preprocessing)#angle-marker--arc)
* [AngleElement](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Primary-Element-Classes-(Preprocessing)#angleelement--diagramelement)
* [LineSegment Marker](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Primary-Element-Classes-(Preprocessing)#line-segment-marker)

### Intersecting Lines : DiagramElement
> Attributes:-
* 4.1 Point: CommonPoint
* 4.2 List<Line> : LineList : List of lines with common intersection point

> HTML Attribute
* commonPoint
* lineList

> Input Structure
```
<intersectingLines>
  <commonPoint></commonPoint>
  <lineList>
    <line></line>
    <line></line>
  </lineList>
</intersectingLines>
```
> Output Structure
```
<intersectingLines>
  <commonPoint></commonPoint>
  <lineList>
    <line></line>
    <line></line>
  </lineList>
</intersectingLines>
```

> Ref HTML Attribute
* intersectLineAttr = pointAttr(commonPoint);lineIndex(i);line_attr(i)
* shortIntersectLineAttr = pointAttr(commonPoint);lineIndex(i);shortLineAttr(i)

### AngleMarkerList : DiagramElement
> Attributes:-
* 4.2 List<AngleMarker> : AngleMarkerList : List of AngleMarkers (Order of markers follow Left-Right,Top-Bottom)

> HTML Attribute
* AngleMarkerList

> Input Structure
```
<angleMarkerList>
  <angleMarker>
    <id>2</id>
    <title>x</title>
  </angleMarker>
  <angleMarker>
    <id>3</id>
    <title>y</title>
  </angleMarker>
</angleMarkerList>
```
### AngleElement : DiagramElement
> Attributes:-
* 7.1 Point : CommonPoint : Common Endpoint(default:'',(0,0))
* 7.2 Ray : LeftRay : Left Ray (startPoint: commonEndpoint, pointCount: 1, pointList: (1;leftPointAttr) , angle: leftAngle)
* 7.3 Ray : RightRay : Right Ray (startPoint: commonEndpoint, pointCount: 1, pointList: (2;leftPointAttr), angle: rightAngle)
* 7.4 AngleMarker : Marker

> Properties:-
* measureType {acute, right, obtuse, straight, reflex, complete}

> HTML Attribute
* commonPoint
* leftRay
* rightRay
* angleMarker

> Structure
```
<angleElement>
  <commonPoint></commonPoint>
  <leftRay></leftRay>
  <rightRay></rightRay>
  <angleMarker></angleMarker>
</angleElement>
```

> Methods:
* calcFields()
```
leftRay.startLocation = commonEndPoint
rightRay.startLocation = commonEndPoint
```

### Polygon : DiagramElement
> Attributes:-
* 8.1 List<Point> : PointList: point list in the correct order

> HTML Attributes:-
* pointList

> Structure
```
<polygon>
  <pointList>
    <point></point>
    <point></point>
  </pointList>
</polygon>
```

### Triangle : Polygon
> Attributes:-
* angleType : {acute,right,obtuse}
* sideType : {scalene,isosceles,equilateral}

> Structure
```
<triangle>
  <pointList>
    <point></point>
    <point></point>
  </pointList>
</triangle>
```
### Quadrilateral : Polygon
> Structure
```
<quadrilateral>
  <pointList>
    <point></point>
    <point></point>
  </pointList>
</quadrilateral>
```

### Sector : Arc
> Attributes:-
* 8.1 LineSegment : JoiningLineSegment: 1 Line segment

> Structure:-
```
<sector>
  <centrePoint></centrePoint>
  <startAngle></startAngle>
  <endAngle></endAngle>
  <radius></radius>
</sector>
```

### Segment : Arc
> Attributes:-
* 8.1 LineSegment : StartLineSegment
* 8.1 LineSegment : EndLineSegment

> Structure:-
```
<segment>
  <centrePoint></centrePoint>
  <startAngle></startAngle>
  <endAngle></endAngle>
  <radius></radius>
</segment>
```

### Circle : Arc
> Attributes:-
* 8.1 Float[-180,180] : StartAngle : 0f
* 8.1 Float[-180,180] : EndAngle : -180f

> Structure:-
```
<circle>
  <centrePoint></centrePoint>
  <radius></radius>
</circle>
```


### Radius : LineSegment
> Attributes:-
* 8.1 float : Radius
* 8.1 Float[-180,180] : AngleX : 0f
* 8.3 Point : CentrePoint

> Structure:-
```
<radius>
  <radius></radius>
  <angleX></angleX>
  <centerPoint></centerPoint>
</radius>
```


### Diameter : Radius


### Graph : DiagramElement
### Clock : DiagramElement
### Direction : DiagramElement
### TransversalSet : DiagramElement
> Attributes:-
* 8.1 Line : transversalLine
* 8.1 List<Line> : LineList
* 8.1 List<AngleMarker> : AngleMarkerList : Id of Angles to be shown with their values


> Properties:-
* lineSetType {parallel, nonParallel, intersecting}

> Structure:-
```
<transversalSet>
  <transversalLine></transversalLine>
  <lineList></lineList>
  <angleMarkerList></angleMarkerList>
</transversalSet>
```