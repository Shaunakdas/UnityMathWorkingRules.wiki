###BaseElement
#### Attrbute
* ElementGO[GameObject]
#### Methods
* initGoProp(ElementGO) - Initialises GameObjects using default values.
* generateElementGO(ParentGO) - Generates GameObjects based element instance values
```
public GameObject generateElementGO(GameObject parentGO){
    GameObject elementPrefab = Resources.Load (LocationManager.COMPLETE_LOC_ELEMENT_TYPE + prefabName)as GameObject;
    ElementGO = BasicGOOperation.InstantiateNGUIGO(elementPrefab,parentGO.transform);
    initGOProp(ElementGO);
    foreach (ChildElement childObject in ChildElementList) {
        childObject.generateElementGO (ElementGO);
    }
    updateGOProp(ElementGO);
    BasicGOOperation.CheckAndRepositionTable (ElementGO);
    return ElementGO;
}
```
* updateGOProp(ElementGO) - Updates GameObject properties based on properties of its children and siblings

### Paragraph

### Line

### Row

### Cell



## Resizing GameObject based on its child GameObjects
### Paragraph

### Line

### Row

### Cell



## Updating GameObject based on related GameObjects 
### Paragraph

### Line

### Row

### Cell



