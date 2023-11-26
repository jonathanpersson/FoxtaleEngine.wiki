# Component Basics

## Introduction
Components are a basic part of the architecture of Foxtale. Put simply, they define attributes for Entities. For instance if an entity has a sprite, it will have a Sprite component. Components can be as simple as plain labels (essentially completely empty components), or contain any amount of data. Each component is updated by its system, for instance AnimatedSprite components are updated by the AnimatedSpriteSystem. This structure reduces repeat code, as the same components can be applied to many different entities.

## Some built-in components
Following are a few built-in components, and their uses.

### Transform2D
The Transform2D component is the most essential component in Foxtale, all 2D entities (entities with Entity2D as base class) contain it. This component holds information regarding an entity's location in the scene, scale, rotation, etc. On the Transform2D component, a position of (0, 0) is the origin point of a Scene2D's space. It is notable that by default UI entities (those deriving UIEntity) use the ScreenSpaceTransform component, not the base Transform2D.

#### ScreenSpaceTransform
The ScreenSpaceTransform is a type of Transform2D component which is meant to be used for UI elements, and any other entities rendered relative to the game window. As such, this is the default transform component used by all entities deriving the UIEntity class. On the ScreenSpaceTransform component, the position (0, 0) is the top left of the game window.

#### Positions on Transform2D vs. ScreenSpaceTransform
Other than differing on how the origin-point of each transform's 2D space, these two transforms' Y-axises are also mirrored. If an entity with a Transform2D component continually moves by one pixel in the positive direction along the Y-axis, it would be moving upward. An entity with a ScreenSpaceTransform with the same behavior would be moving downward.

#### Using transforms
In normal usage Transform components are among the most commonly interacted with, but it is unlikely you will have to specifically differentiate between Transform2D and ScreenSpaceTransform components in practice. This is because these components are automatically added to entities deriving Entity2D, or UIEntity, and can be accessed using the Transform property.

### Sprite
Another fundamental component, and also the simplest of the Sprite components, holds a single (static) sprite.

### AnimatedSprite
This component is much like a normal sprite, but contains a full texture atlas (spritesheet) and animation data. When rendered it automatically updates according to the defined framerate (in frames per second). It is worth noting that texture atlasses used for AnimatedSprite components should contain the frames laid out horizontally.

### AnimationSet
AnimationSet components are used to combine multiple sprite atlasses into a single component. For instance if your entity has multiple animations that play depending on movement, attacking, etc. The spritesheets for each animation are automatically atlassed together as a single texture to optimize for performance.

### Script
Scripts are used to define custom functionality for an Entity, such as controlling a player, or AI behavior. The script component is an abstract class, to use it simply extend it in your own script component and add that to your entity.

#### Script.Initialize()
This method can be overridden to define custom initialization logic if such can't be done in your script component's constructor. This can be useful if you need access to an asset that hasn't loaded upon construction, but is loaded before the component Initialize() call.

#### Script.Update(GameTime gameTime)
This is where you define your script's update logic. This method runs on every frame, and the gameTime variable contains timing data. For example the frame delta, the time the last frame took to render, useful for making physics consistent independent of framerate. Specifically the last frame delta is `gameTime.ElapsedGameTime.TotalSeconds`.
