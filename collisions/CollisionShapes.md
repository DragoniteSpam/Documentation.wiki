There are \*counts on fingers\* eleven different collision shapes available for use int his system. Each is defined by a few simple mathematical properties and has a set of helpful methods to go with them.

Most of the time you probably won't need do do much with the shapes after you create them (except for maybe the `::Set()` method to update its values) but I'll list them for you all the same.

Many of the shapes here are composed in part or in whole by [[Vectors|Vector]] or [matrices](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Maths_And_Numbers/Matrix_Functions/Matrix_Functions.htm).

## Shape Constructors

#### `new ColPoint(position)`

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| position       | Vector3        | The 3D position of the point in space |

A single infinitesimal **Point**. Admittedly this isn't the most useful shape in a 3D collision world, but I included it because you never know when it'll come in handy, and also because describing collisions with the simplest possible 3D shape makes it a bit easier to explain the more complicated ones later.

#### `new ColSphere(position, radius)`

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| position       | Vector3        | The 3D position of the sphere in space |
| radius         | real           | The radius of the sphere |

**Spheres** are like points, but bigger. These are slightly more useful than points in actual games.

#### `new ColAABB(position, half_size)`

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| position       | Vector3        | The 3D position of the AABB in space |
| half_size      | Vector3        | The half side length of each dimension of the AABB |

AABBs (**Axis-Aligned Bounding Boxes**) are boxes with no rotation. Note that the size is defined by the **half side length**, or otherwise by the distance between the center of the box and the corners.

You can also create an AABB with the helper function [`NewColAABBFromMinMax`](CollisionMisc) if you'd instead like to define an AABB by its two corner vertices.

AABBs are used in the [collision world data structures](CollisionWorld) to partition the world for faster collision detection.

#### `new ColOBB(position, size, orientation)`

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| position       | Vector3        | The 3D position of the OBB in space |
| size           | Vector3        | The half side length of each dimension of the OBB |
| orientation    | matrix         | The orientation of the OBB in space, represented by a rotation matrix |

OBBs (**Oriented Bounding Boxes** or **Oblique Bounding Boxes,** depending on who you ask) are boxes with rotation. Most of the geometry in most games (boxes, walls, etc) are going to be OBBs.

AABBs are a special case of an OBB with no rotation, and are therefore somewhat faster to calculate collisions with. If you know you don't need your collision shapes to have rotation, I recommend using those instead.

Neither of these two things sound like real words anymore.

#### `new ColPlane(normal, distance)`

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| normal         | Vector3        | The surface normal of the plane |
| distance       | real           | The closest distance of the plane from the world origin |

**Planes** are an infinite sheet in two directions. They're defined by a surface normal and the nearest distance to the world origin.

In almost all cases, this is going to be your floor, or something like a floor, and your surface normal is going to be your up vector with a distance of 0 to the origin.

Planes are also used in [camera frustum culling](CollisionMisc) to construct the camera frustum.

#### `new ColTriangle(a, b, c)`

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| a              | Vector3        | The first vertex of the triangle |
| b              | Vector3        | The second vertex of the triangle |
| c              | Vector3        | The third vertex of the triangle |

**Triangles** are shapes defined by three vertices. Among other things, three points are guaranteed to all lie on the same plane, which makes them somewhat convenient for computer graphics.

You won't often use triangles on their own in 3D collision systems, but rather arrays of them to create meshes (see below).

#### `new ColMesh(triangle_array)`

*Not to be confused with [ColMesh](https://forum.gamemaker.io/index.php?threads/colmesh-3d-collisions-made-easy.82765/)*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| triangle_array | array<ColTriangle> | An array of triangles |

**Meshes** are arrays of individual triangles which represent a larger object. These can be used to represent complex geometry.

Triangle meshes are sorted into a hierarchy to accelerate collision detection, similar to collision worlds as a whole. Despite this, unlike when it comes to rendering, 3D collision operations on large arrays of triangles isn't very efficient. **Most of the time approximating complex shapes with one or more of the other primitives will produce a better result.**

Meshes on their own can't have any transform information. Most of the time you'll be more interested in using Transformed Models (see below).

#### `new ColTransformedModel(mesh, position*, orientation*)`

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| mesh           | ColMesh        | The triangle mesh to be represented by the Transformed Model |
| position       | Vector3        | The 3D position of the Transformed Model in space (optional, defaults to the Zero Vector) |
| orientation    | matrix         | The orientation of the Transformed Model in space (optional, defaults to the identity matrix) |

#### `new ColTransformedModel(triangle_array, position*, orientation*)`

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| triangle_array | array<ColTriangle> | An array of triangles to be represented by the Transformed Model |
| position       | Vector3        | The 3D position of the Transformed Model in space (optional, defaults to the Zero Vector) |
| orientation    | matrix         | The orientation of the Transformed Model in space (optional, defaults to the identity matrix) |

**Transformed Models** are Meshes with a position offset or a rotation in space. They can be constructed by either wrapping an existing Mesh, or with an array of triangles that a new Mesh will be created from. The contents of a Mesh will not be modified, and you can use one Mesh with as many Transformed Models as you want.

**If you construct a Transformed Model with an array of Triangles instead of a Mesh, a new Mesh will be created from scratch. This is fairly slow so you should only do this if each Transformed Model's mesh is unique.**

#### `new ColLine(start, end)`

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| start          | Vector3        | The starting point of a line |
| end            | Vector3        | The end point of a line |

A **Line** (or a *line segment,* if you have a math teacher or another annoying pedant breathing down your neck) is the shortest distance between two points.

Lines aren't often used in 3D collision worlds themselves, but they can sometimes be useful to assist in Raycasts or to define the center of a

#### `new ColCapsule(line, radius)`

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| line           | ColLine        | A line which runs through the center of the Capsule |
| radius         | real           | The radius of the Capsule around the central line |

While a sphere is defined by a radius around a single point, a **Capsule** is defined by a radius around a Line. These are often used in games to represent humanoid characters because they're not as awkwardly wide as spheres but they have a rounded surface which makes sliding around corners easier than it would be with an AABB or an OBB (though I usually use spheres anyway because it makes my life easier).

#### `new ColRay(start, direction)`

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| origin         | Vector3        | The origin point of the ray |
| direction      | Vector3        | The direction of the ray |

**Rays** are a type of line which extend infinitely in one direction. These aren't intended to be used directly in a collision world, but rather as a utility for things like bullet hitscan, ball trajectories, screen picking with the mouse, or other such operations. See the section on [[Raycasting|CollisionWorld]].