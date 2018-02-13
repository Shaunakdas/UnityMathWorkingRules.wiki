## List of Elements 

### Common Child Elements
* \*List : ChildList  

### DiagramAttribute
* Attributes:-
* 1 int : id
* 2 bool : display

> Methods:
* calcFields() : To calculate values of unknown fields using values of known fields 

### Location : DiagramAttribute
> Attributes
* 1 Vector2 : Location (default:(0,0))
> Structure
```
<location>
  <x></x>
  <y></y>
  <z></z>
</location>
```
###  Label : DiagramAttribute
> Attributes
* 1.1 String : ~~Label~~ Text (default: '')
* 1.2 Vector2 : Location (default:(0,0))
* 1.3a Float[-180,180] : DisplayAngle (default: 0)
* 1.3b Float : Radius (default: 0)

> Child Elements
* text
* location
* displayAngle
* radius

> Structure
```
<label>
  <text></text>
  <location></location>
</label>
```
```
<label>
  <text></text>
  <displayAngle></displayAngle>
  <radius></radius>
</label>
```
> Ref HTML Attribute
* labelAttr = displayAngle;radius;label
* labelAttr = labelX;labelY;label
* shortLabelAttr = label


### DiagramElement : DiagramAttribute
* Attributes:-  
* 0.1 Label : Title(default:'',(0,0))
* 0.2 Vector2 : Scale(default:(1,1,1))
* 0.3 Location : CentreLocation(default:(0,0,0))
* 0.4 float : Width(default: 1f)

###  Point : DiagramElement
> Attributes
* 1.1 Label : Title (default: '',(0,-1),-90,1)
* 1.2 Location : CentreLocation (default:(0,0)

> HTML Attribute
* label
* centreLocation

> Ref HTML Attribute
* pointAttr = labelAngle;pointX;pointY;pointLabel
* shortPointAttr = pointLabel

> Structure
```
<point>
  <label></label>
  <location></location>
</point>
```

### Line segment : DiagramElement
> Attributes:-
* 2.1 Point : **StartPoint** : (x,y) of start point(default:'',(1,0))
* 2.2 Point : EndPoint : (x,y) of end point(default:'',(-1,0))
* 2.3a Float : AngleX : Angle with x-axis(default:0)
* 2.3b Float : Length : Length of line segment(default:2)

> HTML Attribute
* startPoint
* endPoint
* angleX
* length

> Structure
```
<lineSegment>
  <startPoint></startPoint>
  <endPoint></endPoint>
  <location></location>
  <label></label>
</lineSegment>
```
```
<lineSegment>
  <startPoint></startPoint>
  <angleX></angleX>
  <length></length>
  <location></location>
  <label></label>
</lineSegment>
```
> Methods:
* calcFields()
```
\\if EndLocation is null
calcEndLocation()
\\if Slope is null
calcDistance()
calcSlope()
\\Calculating DisplayAngles of Point Labels
calcEndPointLabelAngles()
\\Calculating Location of Title
calcTitleLocation()
```
* calcEndLocation()
```
Vector2 EndLocation = DiagramMethods.calcLinePointWithSlopeDistance(StartPoint.Location,Angle,Distance)
EndPoint = new Point(EndLocation)
```
* calcDistance()
```
Distance = DiagramMethods.calcDistanceBetweenTwoPoints(StartPoint.Location,EndPoint.Location)
```
* calcSlope()
```
AngleX = DiagramMethods.calcLineSlopeWithTwoPoints(StartPoint.Location,EndPoint.Location)
```
* calcEndPointLabelAngles()
```
StartPoint.Label.DisplayAngle = - AngleX
EndPoint.Label.DisplayAngle = AngleX
```
* calcTitleLocation()
```
Title.Location = DiagramMethods.calcLineSegmentTitleLocation(StartPoint.Location,EndPoint.Location)
```
> Ref HTML Attribute
* lineSegAttr = pointAttr(start);pointAttr(end)
* shortLineSegAttr = angle;pointAttr(start);shortPointAttr(end)


### ArrowHead : DiagramElement
* Attributes:-  
* 0.1 float : AngleX(default:'',(0,0))
* 0.2 Point : StartPoint

### Ray : LineSegment
> Attributes:-
* 1.0 List<Point> : PointList : Point List (pointIndex;shortPointAttr)
* 1.1 ArrowHead : EndArrowHead : Ending Arrow

> HTML Attribute
* startLocation
* endLocation
* angleX
* length
* pointList

> Structure
```
<ray>
  <label></label>
  <pointList>
    <point></point>
    <point></point>
  </pointList>
</ray>
```
> Methods:
* calcFields()
```
StartLocation = PointList[0].Location
EndLocation = PointList[-1].Location
calcDistance()
calcSlope()
//Calculating EndArrow Location and AngleX
calcEndArrowLocation()
```
* calcEndArrowLocation()
```
EndArrowHead.AngleX = AngleX
EndArrowHead = DiagramMethods.calcEndArrowLocation(PointList[-1].Location,AngleX)
```


> Ref HTML Attribute
* rayAttr = pointAttr(start);pointCount;pointIndex(i);pointAttr(i)
* shortRayAttr = angle;pointAttr(start);pointCount;pointIndex(i);shortPointAttr(i)

### Line : Ray
> Attributes:-
* 1.1 ArrowHead : StartArrowHead : Starting Arrow

> HTML Attribute
* startLocation
* endLocation
* angleX
* length
* pointList

> Structure
```
<line>
  <startLocation></startLocation>
  <endLocation></endLocation>
  <label></label>
  <pointList>
    <point></point>
    <point></point>
  </pointList>
</line>
```

> Methods:
* calcFields()
```
StartLocation = PointList[0].Location
EndLocation = PointList[-1].Location
calcDistance()
calcSlope()
calcEndArrowLocation()
calcStartArrowLocation()
calcTitleLocation()
```
* calcStartArrowLocation()
```
StartArrowHead.AngleX = AngleX
StartArrowHead = DiagramMethods.calcStartArrowLocation(PointList[0].Location,AngleX)
```
* calcTitleLocation()
```
Title.AngleX = AngleX
Title.Location = DiagramMethods.calcLineTitleLocation(StartPoint.Location,EndPoint.Location,Title.Text)
```
> Ref HTML Attribute
* lineAttr = label;pointCount;pointIndex(i);pointAttr(i)
* shortLineAttr = angle;label;pointCount;pointIndex(i);shortPointAttr(i)


### Intersecting Lines : DiagramElement
> Attributes:-
* 4.1 Point: CommonPoint
* 4.2 List<Line> : LineList : List of lines with common intersection point

> HTML Attribute
* commonPoint
* lineList

> Structure
```
<line>
  <commonPoint></commonPoint>
  <lineList>
    <line></line>
    <line></line>
  </lineList>
</line>
```

> Ref HTML Attribute
* intersectLineAttr = pointAttr(commonPoint);lineIndex(i);line_attr(i)
* shortIntersectLineAttr = pointAttr(commonPoint);lineIndex(i);shortLineAttr(i)


### Opposite Rays 
> Attributes:-
* 6.1 Point : CommonPoint : Common Endpoint(default:'',(0,0))
* 6.2 Ray : LeftRay : Left Ray (startPoint: commonEndpoint, pointCount: 1, pointList: (pointIndex;shortPointAttr), angle: 0)
* 6.3 Ray : RightRay : Right Ray (startPoint: commonEndpoint, pointCount: 1, pointList: (pointIndex;shortPointAttr), angle: 0)

> HTML Attribute
* commonPointAttr
* leftLabel
* rightLabel
* angle

> Structure
```
<opoositeRays>
  <commonPoint></commonPoint>
  <leftRay></leftRay>
  <rightRay></rightRay>
</opoositeRays>
```

> Ref HTML Attribute
* oppRayAttr = pointAttr(common);pointAttr(left);pointAttr(right)
* shortOppRayAttr = angle;pointAttr(common);shortPointAttr(left);shortPointAttr(right)

> Ref HTML Attribute
* angleAttr = pointAttr(common);leftAngle;pointAttr(left);rightAngle;pointAttr(right)
* shortAngleAttr = pointAttr(common);leftAngle;shortPointAttr(left);rightAngle;shortPointAttr(right)

### Arc : DiagramElement
> Attributes:-
* 8.1 Point : CentrePoint: ref point
* 8.2 Float[-180,180] : StartAngle : Start Angle
* 8.2 Float[-180,180] : EndAngle : End Angle
* 8.3 Float : Radius : radius of arc

> HTML Attributes:-
* centrePoint
* startAngle
* endAngle
* radius

> Structure
```
<angle>
  <centrePoint></centrePoint>
  <startAngle></startAngle>
  <endAngle></endAngle>
  <radius></radius>
</angle>
```

### Angle Marker : Arc
> Attributes:-
* 8.1 int : MarkerCount : Marker Count
* 8.2 Radius- Default Value: 1.0f

> HTML Attributes:-
* centrePoint
* startAngle
* endAngle
* radius
* markerCount

> Structure
```
<angleMarker>
  <arcList>
    <arc></arc>
  </arcList>
</angleMarker>
```
```
<angleMarker>
  <markerCount></markerCount>
</angleMarker>
```

> Ref HTML Attribute
* shortAngleMarkerAttr = markerCount;order;refPointAttr

### AngleElement : DiagramElement
> Attributes:-
* 7.1 Point : CommonPoint : Common Endpoint(default:'',(0,0))
* 7.2 Ray : LeftRay : Left Ray (startPoint: commonEndpoint, pointCount: 1, pointList: (1;leftPointAttr) , angle: leftAngle)
* 7.3 Ray : RightRay : Right Ray (startPoint: commonEndpoint, pointCount: 1, pointList: (2;leftPointAttr), angle: rightAngle)
* 7.4 AngleMarker : Marker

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
### Line Segment Marker : DiagramElement 
> Attributes:-
* 9.1 int : MarkerCount
* 9.2 int : LineSegmentList : List of Line Segments

> HTML attribute:-
* lineSegmentList
* markerCount

> Structure
```
<lineSegmentMarker>
  <lineSegmentList>
    <lineSegment></lineSegment>
  </lineSegmentList>
</lineSegmentMarker>
```
```
<lineSegmentMarker>
  <markerCount></markerCount>
</lineSegmentMarker>
```

> Ref HTML Attribute:-
* shortAngleMarkerAttr = lineSegmentId;markerCount




## Pending
### DragDrop Attribute
1. Zoomable
* Pinch to zoom
2. Rotatable
* Two finger touch rotation
3. Draggable 
4. Droppable
* exact match

### Construction Tool