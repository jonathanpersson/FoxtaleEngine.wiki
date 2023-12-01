# Component: Colliders
Colliders are components that allow entities to calculate collision. On a surface level colliders define an entity's physical size and location. Essentially, colliders define the actual computed "shape" of an entity.

## How do they work?
Simply put, a collider component is added to an entity with a transform component, and can then be used to allow physical interactions, and other behaviors related to collision. As of writing, Foxtale contains one pre-defined collider component, `Box2DCollider`, which defines a collider in the shape of a rectangle. Custom colliders can be any shape, however the more complex the shape, the higher the performance impact. Conversely, though, the more colliders in a scene, the higher the performance impact. As such a balance between simplicity, and quantity is required.

## Structure of a collider
The collider component itself is very simple, it contains a `Mesh2D` which represents the entity's physical area. The `Mesh2D` structure on the other hand, is a bit more complex.

### Mesh2D
Since Foxtale is primarily a 2D-game engine, essentially everything that is visible in-game consists of sprites, essentially square or rectangular images. This means that in a lot of scenarios rectangles are sufficient for calculating something such as ground collision, entity interactions, etc. However, a lot of sprites are not perfect rectangles taking up the entire area of the sprite image. This means that using rectangles for collision detection can introduce inaccuracy. While a certain degree of error is negligible in many cases, there are cases where being able to define more specific shapes is needed.

One potential method is to base colliders entirely on which pixels in an image are opaque vs. transparent at any given frame, however such a method may be *too* precise and demanding.

Because of this Foxtale uses meshes for collision detection. Most times meshes are used it's in a 3D context where they describe three dimensional volumes, but they can just as well be used to describe two-dimensional areas. A `Mesh2D` consists of a collection of `Tri2D` structures, which themselves contain a collection of three `Vertex2D` structures. Tris are chosen over other polygon alternatives as calculating intersection on a tri is fairly mathematically simple. However, defining custom collider shapes using tris can be an unnecessarily complex process, therefore Foxtale also contains a `Polygon2D` structure, which can be used to define any arbitrary polygon, and then be converted to a `Mesh2D` consisting of `Tri2D`s.

#### Polygon2D -> Mesh2D
A `Polygon2D` defines a shape consisting of any number of vertices (`Vertex2D`), with edges (`Edge2D` structures) connecting them.

#### Tri2D => Polygon2D but Tri2D <=/=> Polygon2D
Normally, a tri is a polygon with three vertices, and three edges connecting them. In Foxtale this is almost the case, however the `Tri2D` type does not contain instances of the edges connecting its vertices. This is a deliberate choice, as the edges connecting the vertices are *implicit*, there is only one possible way to arrange edges between the three vertices of a tri. As such a `Tri2D` can be converted to an instance of `Polygon2D` easily. However, as a `Polygon2D` can both contain any number of vertices, and **must** define edges, a `Tri2D` is not equivalent to a `Polygon2D`, even if the single case of a `Polygon2D` with three vertices may make it seem so.