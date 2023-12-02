# Entities
Entities are one of the most essential building blocks of Foxtale as an ECS implementation. On a base level, entities are collections of behavior and properties that essentially *are* the game. Basically, anything the player can see, or interact with, is an entity, or part of one.


## Entity Components
On its own, an entity doesn't do anything. Entities should ideally not contain any behavior or logic. Instead components, which are reusable pieces of behavior or data, are used to give an entity a behavior.

## Entities in Foxtale
Foxtale currently contains three kinds of entities. These are `Entity`, `Entity2D`, and `UIEntity`. These entities form a hierarchy of sorts in that both `Entity2D` and `UIEntity` derive `Entity`, which itself implements the `IEntity` interface. `UIEntity` is very similar to the `Entity2D` type in that they both work in a two-dimensional context, but differ in that `UIEntity` uses a ScreenSpaceTransform and implements `IUIEntity` while `Entity2D` uses a Transform2D and only derives `Entity`. While technically any of these entities could be used for anything, they do have intended uses, and are differentiated between as a result.

### Entity
The most basic entity. As it doesn't contain any transform component by default it could be considered global, or omnipresent when active in a scene. Its behavior should be one that is universally applicable and does not rely on any transform.

### Entity2D
An entity containing a Transform2D component by default. This should be used for any entity that exists within two dimensions, and which isn't exclusively within the screen space.

### UIEntity
An entity containing a ScreenSpaceTransform component by default. Should be used for any entity that exists within two dimensions, exclusively within the screen space. That is, anything that is part of a UI, HUD, or similar.