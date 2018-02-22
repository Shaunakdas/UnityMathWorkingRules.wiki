## Building Blocks
* Order of Building block PointList -> LineSegmentList -> RayList -> LineList -> ArcList -> AngleMarkerList
* Every Building block will refer to all the building blocks built before it by id. ``eg. LineList will refer to Points in PointList``

### PointList : DiagramElement
> Attributes:-
* 4.2 List<Point> : PointList : List of Points (Order of Points follow Left-Right,Top-Bottom)

> HTML Attribute
* PointList

> Input Structure
```
<pointList>
  <point title="A" centerLocation="1,2,3" />
  <point title="B" centerLocation="2,3" />
  <point centerLocation="0,1" />
</pointList>
```

> Output Structure
```
<pointList>
  <point>
    <id>1</id>
    <title>A</title>
    <centerLocation>1,2,3</centerLocation>
  </point>
  <point>
    <id>2</id>
    <title>B</title>
    <centerLocation>2,3</centerLocation>
  </point>
  <point>
    <id>3</id>
    <centerLocation>0,1</centerLocation>
  </point>
</pointList>
```

### LineSegmentList : DiagramElement
> Attributes:-
* 4.2 List<Point> : LineSegmentList : List of LineSegments (Order of Lines follow is based on Points)

> HTML Attribute
* PointList

> Input Structure
```
<lineSegmentList>
  <lineSegment startPointId="1" endPointId="3" centerLocation="0.5,1.3,5.6" title="l" />
  <lineSegment startPointId="2" endPointId="3" title="m" />
  <lineSegment startPointId="1" endPointId="3" location="0,1,5.6"/>
</lineSegmentList>
```

> Output Structure
```
<lineSegmentList>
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
  <lineSegment>
    ..
  </lineSegment>
  ..
</lineSegmentList>
```


### RayList : DiagramElement
> Attributes:-
* 4.2 List<Point> : RayList : List of Rays (ids of Rays is based on order in this list)

> HTML Attribute
* PointList

> Input Structure
```
<RayList>
  <Ray startPointId="1" endPointId="3" centerLocation="0.5,1.3,5.6" title="l" />
  <Ray startPointId="2" endPointId="3" title="m" />
  <Ray startPointId="1" endPointId="3" location="0,1,5.6"/>
</RayList>
```

> Output Structure
```
<RayList>
  <Ray>
    <title>l</title>
    <centerLocation>0.5,1.3,5.6</centerLocation>
    <startPoint>
      <id>1</id>
    </startPoint>
    <endPoint>
      <id>3</id>
    </endPoint>
  </Ray>
  <Ray>
    ..
  </Ray>
  ..
</RayList>
```

### LineList : DiagramElement
> Attributes:-
* 4.2 List<Point> : LineList : List of Lines (ids of Lines is based on order in this list)

> HTML Attribute
* PointList

> Input Structure
```
<lineList>
  <line startPointId="1" endPointId="3" centerLocation="0.5,1.3,5.6" title="l" />
  <line startPointId="2" endPointId="3" title="m" />
  <line startPointId="1" endPointId="3" location="0,1,5.6"/>
</lineList>
```

> Output Structure
```
<lineList>
  <line>
    <title>l</title>
    <centerLocation>0.5,1.3,5.6</centerLocation>
    <startPoint>
      <id>1</id>
    </startPoint>
    <endPoint>
      <id>3</id>
    </endPoint>
  </line>
  <line>
    ..
  </line>
  ..
</lineList>
```

### AngleMarkerList : DiagramElement
> Attributes:-
* 4.2 List<AngleMarker> : AngleMarkerList : List of AngleMarkers (Order of markers follow Left-Right,Top-Bottom)

> HTML Attribute
* AngleMarkerList

> Input Structure
```
<angleMarkerList>
  <angleMarker id="2" title="x" />
  <angleMarker id="3" title="y" />
</angleMarkerList>
```
> Output Structure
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