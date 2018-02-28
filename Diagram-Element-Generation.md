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

