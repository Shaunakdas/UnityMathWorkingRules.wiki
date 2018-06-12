## Dev Steps
```
1. Adding a Canvas
2. Attaching HTML PArser Test to Canvas Component
// Dont worry about the GameObject References on top of HTMLParserTest
3. Update BasicGOOperation.InstantiateNGUIGO method to remove references to NGUITools. Add Method to add GameObject with given parentTransform.
4. Update ComprehensionBody.generateElementGO 
4.1 Check prefab "ComprehensionBodyPF" and make an equivalent prefab for UUI.Name the new prefab with "ComprehensionBodyPF" and name the older one <name>Ngui
4.2 Updating Paragraph.generateElementGO
4.2.1 method_4.1("ComprehensionParaPF")
4.2.2 method_4.1("QuestionStepParaPF")
4.2.2.1 Writing a replacement for UITable 
4.2.3 Writing replacement for `GO.GetComponent<UITable> ().columns`
4.2.4 Updating addStartWorkingRuleBtn
4.2.4.1 method_4.1("StartWorkingRuleBtnPF")
4.2.4.2 Writing replacement for EventDelegate(UIButton.click)
4.2.5 method_4.1("CenterContentScrollViewPF")
4.2.6 Updating Line.generateElementGO
```