## After every Texdraw width increase
### Intro:
* After draw of each new character in TexDraw, repositioning the parent so that there is no lag in repositioning
### Process: 
1. TexDraw first sets its text with the whole string
2. ``TexLength : TEXPerCharacterBase`` calls ``OnBeforeSubtitution``, which sets count and approx. count to 0 to start counting total visible characters.
2. Then it takes each character and calls ``Subtitute`` method, which increases counter and calls following method ``resizeTexCell``:-
> Based on its current fontSize and screen size, modifies the font size.

> Extends the width with each increment in counter.

> If the text has ``\\n``, it adds ``TEXSupNewLine`` component(which add a new line to Tex) and stops extending the width by stop incrementing the counter.

> Count Spaces and add it to counter. Based on it, calculate the max of screen width and itself and set it to that. 
```
texComponent.width = Mathf.Min ((int)(scale_x * sizeMultiplier * (m_Count + spaceCount + 1)), Screen.width - 30);
```
3. Reposition the parent after it is done.
## After TexDraw Element draw is finsihed
### Intro:
* After draw of whole transform of TexDraw, repositioning the parent to correct the table structure.
### Process: 
> Alpha Animation triggers TexDraw ``ModifyMesh`` in each frame during the animation is ongoing.Thats why we need to set a flag which will tell TexDraw that the animation has finished.
1. ``AlphaAnim`` method in ``displayElementGOAnim`` checks if the current transform is a TexDraw, then triggers ``triggerReposition``which sets repositionTrigger to true
2. ModifyMesh is called after the complete draw of 1 texdraw transform is finished.