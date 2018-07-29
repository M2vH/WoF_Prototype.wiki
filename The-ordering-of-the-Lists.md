# Rendering order

The order of the rendering is controlled inside the [ContentManager.cpp](WoF_Prototype/Project/WorldOfFacades/CContentManagement.cpp) 

* SceneObjects
* PersistantObjects
* UIObjects

The lists are filled in the Scene files of the game.  
The content of the lists is rendered in `last in - first out` order.

The game contains the following scenes

* MainScene
* InhouseScene

## Main Scene

Find the file [here](WoF_Prototype/Project/WorldOfFacades/MainScene.cpp)   
The Objects in order of their appearance in the game from back to front

### SceneObjects

* Sky with stars
* Moon
* Montains
* Trees
* Ground

```
!! Add objects to `SceneObjectsList` in reverse order
```

### PersistantObjects

* NPCs
* Items
* Player
* Foreground

```
!! Add objects to `PersistantObjectsList` in reverse order
```

### UIObjects

* Inventory
* MissionControl
* Dialog

```
The UIObjects do not overlay, so ordering in list has no effect.
```






