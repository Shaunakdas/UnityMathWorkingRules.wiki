## Pre-processing Screenplays
* Script will run on screenplays excel sheet and convert user-friendly element tags like ``Clock``, ``NorthWest``, etc into a combination of primitive element tags like ``LineSegment``, ``AngleMarker``.

### Primary Element Classes
* Examples: ``LineSegment``, ``Arc``, ``AngleMarker``
* will compose the output elements of user-friendly tags
* [Documentation](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Primary-Element-Classes-(Preprocessing))

### Secondary Element Classes
* Examples: ``Clock``, ``Transversal Lines``
* will be used by users directly to write questions
* Will calculate attributes of primary elements in the output element
* [Documentation](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Secondary-Element-Class-(Preprocessing))

### Building Block Element Classes
* Examples: ``PointList``, ``ArcList``
* is generated/written to act as the building block for all secondary element. Every Secondary Element is written referencing all these elements by id only.
* [Documentation](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Building-Block-Elements-(Preprocessing))

### Drawing Element Classes
* Examples: `CreatePoint`, `SelectableLine` , `SideBisector`
* Will be used by users to write Drawing Elements in concise form.
* Will calculate attributes of primary drawing elements.
* [Documentation]()

## Processing Screenplays in Mobile
### Drawing Board
* Class to hold all the info regarding drawing board at any point in time.
* will have corresponding HTML representation 
* States:-
1. Diagram Processor : To create starting diagrams based on given html structure
2. Drawing Processor : Based on user input, more diagrams will be added and hence will be stored a html. 

### Diagram Processor
* will be used to draw diagram elements in drawing board based on starting drawing board
* [Documentation](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Diagram-Element-Classes-(Mobile))

### Drawing Processor
* will be used to draw elements based on user input.
* [Documentation](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Drawing-Processor-Classes-(Mobile))

### Post-processing
* will be used after drawing processing is finished
* Will be used to count all the primary elements created in drawing processing.
* [Documentation](https://github.com/Shaunakdas/UnityMathWorkingRules/wiki/Mobile-Screenplays-Post-processing)

### Links to be used
* [Link](https://gamedev.stackexchange.com/questions/118880/recognize-hand-drawn-shape/118897) to check if user drew shape same as given shape.
* [Link](https://medium.com/@hyperparticle/draw-2d-physics-shapes-in-unity3d-2e0ec634381c) to draw any shape in Physics.