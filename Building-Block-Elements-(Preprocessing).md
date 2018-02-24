## Building Blocks
* Order of **Independent Building block** PointList -> LineSegmentList -> RayList -> LineList -> ArcList -> AngleMarkerList
* Every Building block will refer to all the building blocks built before it by id. ``eg. LineList will refer to Points in PointList``
* **Dependent Building block** can be introduced after any independent building block. 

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

### (Dependent) Point : DiagramElement
> Summary:-
* This point can be dependent on line segment, arc or any independent building block. That independent building block can be used to calculate position of this dependent building block. 

> Attributes:-

> HTML Attribute
* Point

> Input Structure based on line segment
```
//position will be calculated from start to end of line segment considering percentage
<point title="A" lineSegmentIdList="1" percentagePosition="75" />
```

> Output Structure based on line segment
```
<point>
  <id>8</id>
  <title>
    <text>A</text>
    <location>-1,-1</location>
  </title>
  <centerLocation>1,2,3</centerLocation>
</point>
<lineSegment>
  <id>1</id>
  ..
  ..
  <associatedElementList>
    <point><id>8</id></point>
  </associatedElementList>
</lineSegment>
```

> Input Structure based on arc
```
//position will be calculated from start to end of arc considering angle
<point title="B" titlePosition="outer|inner" arcIdList="2" anglePosition="75" />
```

> Output Structure based on arc
```
<point>
  <id>9</id>
  <title>
    <text>B</text>
    <location>2,-1</location>
  </title>
  <centerLocation>4,5</centerLocation>
</point>
<arc>
  <id>1</id>
  ..
  ..
  <associatedElementList>
    <point><id>8</id></point>
  </associatedElementList>
</arc>
```

### LineSegmentList : DiagramElement
> Attributes:-
* 4.2 List<Point> : LineSegmentList : List of LineSegments(& Rays and Lines) (id of lineSegments is based on its serial)

> HTML Attribute
* PointList

> Input Structure
```
<lineSegmentList>
  <lineSegment startPointId="1" endPointId="3" centerLocation="0.5,1.3,5.6" title="l" type="line|lineSegment|ray"/>
  <lineSegment startPointId="2" endPointId="3" title="m" type="ray"/>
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
  <ray>
    ..
  </ray>
  ..
</lineSegmentList>
```
#### (Dependent) LineSegment : DiagramElement

> Input Structure based on arc
```
//position will be calculated from start to end of arc considering angle
<lineSegment title="B" dependentType="joining|bisector|tangent" length="5" arcIdList="2" />
```

> Output Structure based on arc
```
<point>
  <id>10</id>
  <centerLocation>4,5</centerLocation>
</point>
<point>
  <id>11</id>
  <centerLocation>-4,5</centerLocation>
</point>
<lineSegment>
  <id>5</id>
  <title>l</title>
  <startPoint>
    <id>10</id>
  </startPoint>
  <endPoint>
    <id>11</id>
  </endPoint>
</lineSegment>
<arc>
  <id>1</id>
  ..
  ..
  <associatedElementList>
    <point><id>10</id></point>
    <point><id>11</id></point>
    <lineSegement><id>5</id></lineSegment>
  </associatedElementList>
</arc>
```


### ArcList : DiagramElement
> Attributes:-
* 4.2 List<Arc> : ArcList : List of Arcs (id of Arcs is based on its serial)

> HTML Attribute
* PointList

> Input Structure
```
<arcList>
  <arc startAngle="0" endAngle="360" centerLocation="0.5,1.3,5.6" title="l" centerPointId="2" type="fullCircle|halfCircle|quarterCircle"/>
  <arc startAngle="0" title="m" type="fullCircle" centerPointId="3"/>
  <arc startAngle="0" endAngle="180" location="0,1,5.6"  centerPointId="1"/>
</arcList>
```

> Output Structure
```
<arcList>
  <arc>
    <title>l</title>
    <centerPoint>
      <id>2</id>
    </centerPoint>
    <centerLocation>0.5,1.3,5.6</centerLocation>
    <startAngle>
      <id>0</id>
    </startAngle>
    <endAngle>
      <id>360</id>
    </endAngle>
  </arc>
  <arc>
    ..
  </arc>
  ..
</arcList>
```


### AngleMarkerList : DiagramElement
> Attributes:-
* 4.2 List<AngleMarker> : AngleMarkerList : List of AngleMarkers (id of Arcs is based on its serial)
* StartAngle and EndAngles will be calculated based on slope of referring lines

> HTML Attribute
* AngleMarkerList

> Input Structure
```
<angleMarkerList>
  <angleMarker centerPointId="2" startLineId="2" endLineId="3" title="x" />
  <angleMarker centerPointId="3" startLineId="1" endLineId="2" title="y" />
</angleMarkerList>
```
> Output Structure
```
<angleMarkerList>
  <angleMarker>
    <centerPoint>
      <id>2</id>
    </centerPoint>
    <startAngle>50</startAngle>
    <endAngle>150</endAngle>
    <title>x</title>
  </angleMarker>
  <angleMarker>
    <centerPoint>
      <id>2</id>
    </centerPoint>
    <startAngle>50</startAngle>
    <endAngle>150</endAngle>
    <title>x</title>
  </angleMarker>
</angleMarkerList>
```