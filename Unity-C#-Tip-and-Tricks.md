### Adding method to Delegate
onFinished() is a delegate

`
SpringPanel.Begin (ScrollPanelGO (), ScrollPosDiff, 8f).onFinished += delegate{
    SpringPosition.Begin (ElementGO, DragPosDiff, 0.1f);
        };
`


### Adding Callback to List of Delegates
onClick is a List<Delegate)

`
EventDelegate.Set(PostSubmitTableGO.GetComponentInChildren<UIButton>().onClick, delegate() { 
     (this.Parent as ComprehensionBody).nextParaTrigger(); 
});	
`
