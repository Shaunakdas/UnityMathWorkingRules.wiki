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

### SecondaryElement : DiagramElement
> Attributes:-
* 4.1 String: Name

### Intersecting Lines : DiagramElement
> Attributes:-
* 4.1 Point: CommonPoint
* 4.2 List<Line> : LineList : List of lines with common intersection point

> HTML Attribute
* commonPoint
* lineList

> Input Structure
```
<intersectingLines lineIdList="1,3" commonPointId="2" />
```
> Output Structure
```
<secondaryElement>
  <elementName>IntersectingLines</elementName>
  <commonPoint>
    <id>1</id>
  </commonPoint>
  <lineList>
    <line>
      <id>1</id>
    </line>
    <line>
      <id>3</id>
    </line>
  </lineList>
</secondaryElement>
```

> Ref HTML Attribute
* intersectLineAttr = pointAttr(commonPoint);lineIndex(i);line_attr(i)
* shortIntersectLineAttr = pointAttr(commonPoint);lineIndex(i);shortLineAttr(i)

### AngleElement : SecondaryElement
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

> InputStructure
```
<angleElement commonPointId="1" leftLineSegmentId="2" rightSegmentId="3" angleMarkerId="2" />
```

> OutputStructure
```
<secondaryElement>
  <elementName>Polygon</elementName>
  <leftRay><id>2</id></leftRay>
  <rightRay><id>3</id></rightRay>
  <angleMarker><id>2</id></angleMarker>
</secondaryElement>
```

> Methods:
* calcFields()
```
leftRay.startLocation = commonEndPoint
rightRay.startLocation = commonEndPoint
```

### Polygon : SecondaryElement
> Attributes:-
* 8.1 List<Point> : PointList: point list in the correct order

> HTML Attributes:-
* pointList

> InputStructure
```
<polygon pointIdList="1,2,4" lineSegmentIdList="5,6,7" />
<polygon pointIdList="1,2,4" lineSegmentIdList="5,6,7" angleMarkerIdList="3"/>
```

> OutputStructure
```
<secondaryElement>
  <elementName>AngleElement</elementName>
    <point><id>1</id></point>
    <point><id>2</id></point>
    <point><id>4</id></point>
  </pointList>
  <lineSegmentList>
    <lineSegment><id>5</id></lineSegment>
    <lineSegment><id>6</id></lineSegment>
    <lineSegment><id>7</id></lineSegment>
  </lineSegmentList>
</polygon>
```

### Triangle : Polygon
> Attributes:-
* angleType : {acute,right,obtuse}
* sideType : {scalene,isosceles,equilateral}

> InputStructure
```
<triangle pointIdList="1,2,4" lineSegmentIdList="5,6,7" angleMarkerIdList="3,4,7"/>
```
### Quadrilateral : Polygon
> InputStructure
```
<quadrilateral pointIdList="1,2,4,5" lineSegmentIdList="5,6,7,8" angleMarkerIdList="3,4,7"/>
```

### Sector : SecondaryElement
> Attributes:-
* 8.1 LineSegment : JoiningLineSegment: 1 Line segment
* 8.2 Arc : ChildArc
> InputStructure
```
<sector childArcId="1" joiningLineSegmentId="5"/>
```

> Output Structure:-
```
<sector>
  <arc><id>1</id></arc>
  <lineSegment><id>5</id></lineSegment>
</sector>
```

### Segment : SecondaryElement
> Attributes:-
* 8.1 LineSegment : StartLineSegment
* 8.1 LineSegment : EndLineSegment
* 8.2 Arc : ChildArc

> InputStructure
```
<sector childArcId="1" startLineSegmentId="5" endLineSegmentId="4" />
```

> Output Structure:-
```
<secondaryElement>
  <elementName>Sector</elementName>
  <arc><id>1</id></arc>
  <startLineSegment><id>5</id></startLineSegment>
  <endLineSegment><id>4</id></endLineSegment>
</secondaryElement>
```
### Circle : SecondaryElement
> Attributes:-
* 8.1 Arc : Arc

> InputStructure
```
<circle arcId="1" />
```

> Output Structure:-
```
<secondaryElement>
  <elementName>Circle</elementName>
  <arc><id>3</id></arc>
</secondaryElement>
```


### Radius : SecondaryElement
> Attributes:-
* 8.1 LineSegment : Radius
> InputStructure
```
<radius lineSegmentId="4" />
```

> OutputStructure:-
```
<secondaryElement>
  <elementName>Radius</elementName>
  <lineSegment><id>4</id></lineSegment>
</secondaryElement>
```


### Diameter : Radius

> InputStructure
```
<diameter lineSegmentId="4" centerPointId="2"/>
```

> OutputStructure:-
```
<secondaryElement>
  <elementName>Diameter</elementName>
  <lineSegment><id>4</id></lineSegment>
  <centerPoint><id>4</id></centerPoint>
</secondaryElement>
```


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

> InputStructure
```
<transversalSet transversalLineId="4" lintSegmentIdList="2,3" angleMarkerIdList="1,4" />
```

> Structure:-
```
<secondaryElement>
  <elementName>TransversalSet</elementName>
  <transversalLine></transversalLine>
  <lineSegmentList>
    <lineSegment><id>2</id></lineSegment>
    <lineSegment><id>3/id></lineSegment>
  </lineSegmentList>
  <angleMarkerList>
    <angleMarker><id>1</id></angleMarker>
    <angleMarker><id>4</id></angleMarker>
  </angleMarkerList>
</secondaryElement>
```