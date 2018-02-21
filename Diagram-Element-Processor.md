## Primary Elements
* [Point](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Product-Requirements-for-Diagram-Line%5BUPDATED%5D#point--diagramelement)
* [Line Segment](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Product-Requirements-for-Diagram-Line%5BUPDATED%5D#line-segment--diagramelement)
* [ArrowHead](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Product-Requirements-for-Diagram-Line%5BUPDATED%5D#arrowhead--diagramelement)
* [Ray](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Product-Requirements-for-Diagram-Line%5BUPDATED%5D#ray--linesegment) ?
* [Line](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Product-Requirements-for-Diagram-Line%5BUPDATED%5D#line--ray) ?
* [Intersecting Lines](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Product-Requirements-for-Diagram-Line%5BUPDATED%5D#intersecting-lines--diagramelement) Secondary
* [Arc](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Product-Requirements-for-Diagram-Line%5BUPDATED%5D#arc--diagramelement)
* [AngleMarker](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Product-Requirements-for-Diagram-Line%5BUPDATED%5D#angle-marker--arc)
* [AngleElement](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Product-Requirements-for-Diagram-Line%5BUPDATED%5D#angleelement--diagramelement)
* [LineSegment Marker](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Product-Requirements-for-Diagram-Line%5BUPDATED%5D#line-segment-marker--diagramelement)

## Secondary Elements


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

### Polygon : DiagramElement
### Triangle : Polygon
### Quadrilateral : Polygon
### Sector : Arc
### Graph : DiagramElement
### Clock : DiagramElement
### Direction : DiagramElement
### Transversal : DiagramElement

