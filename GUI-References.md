## NGUI Reference
### Scripts/Elements/Cell
#### `generateElementGO`
* 58 :  Create Gameobject
```
GameObject cellGO = BasicGOOperation.InstantiateNGUIGO (prefab, parentGO.transform);
```
* 65 : Reposition Table
```
BasicGOOperation.CheckAndRepositionTable (cellGO);
```
### Scripts/Elements/ComprehensionBody
* 95 : Crreate Gameobject
```
ElementGO = BasicGOOperation.InstantiateNGUIGO(ComprehensionBodyPF,parentGO.transform);
```