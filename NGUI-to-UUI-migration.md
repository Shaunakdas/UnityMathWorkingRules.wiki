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
4.2.6.1 method_4.1("LatexTextLinePF")
4.2.6.2.1 Replacement of GetComponent<UILabel>
4.2.6.2.2 Replacement of GetComponent<TEXDrawNGUI>
4.2.6.2.3 Modification of BasicGOOperation.setText
4.2.6.2 method_4.1("TableLinePF")
4.2.6.2 method_4.1("SelectBtnCellPF")
```
## Test ScreenPlay
```
<body code='working-rule-for-comparing-multiple-numbers'>
    <!-- 04 comparing-numbers -->
    <p type='comprehension' align='vertical'>
      <line type='text' locationType='top'> Compare following numbers \n 250115, 2496, 255006 </line>
    </p>
    <p type='question_step' align='vertical' correctType='single_correct'>
      <line type='text' locationType='top'>In the remaining 2 numbers, find the largest digit where 2 numbers differ</line>
      <line type='post_submit_text'>Now we know digit at the thousands place of 255006 is greater than 250105</line>
      <line type='text'>250105 and 255006</line>
      <line type='table'>
        <trow>
          <tcell type='selectable_button' answer='0'>2</tcell>
        </trow>
      </line>
    </p>
  </body>
```

# Steps to integrate NGUI and UUI
### Jelly 3 unityPackage addition to git
### NGUI Background Images Removal/Transparent setting
* Prefabs List
1. ComprehensionBodyPF : `self` and `self->BG - Stripes`
2. ComprehensionParaPF : `self` and `self->BG - Stripes`
3. QuestionStepParaPF : `self` and `self->BG - Stripes`
### NGUI Screen size fitting
### NGUI and Canvas Layer UI Layer Ordering
### Animation Sequencing
### Jelly Animation Triggers Class