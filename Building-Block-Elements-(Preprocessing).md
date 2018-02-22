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
<lineSegment>
  <startPoint></startPoint>
  <endPoint></endPoint>
  <location></location>
  <title></title>
</lineSegment>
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