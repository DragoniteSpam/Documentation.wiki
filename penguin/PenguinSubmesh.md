A class that will individual vertex buffers from [[Penguin]].

## Properties

### name

*Type: string*

The name of the vertex buffer submesh (or material), as saved from the editor.

### vbuff

*Type: vertex buffer*

The vertex buffer itself. Can be submitted manually, or using the `Render() method.

## Methods

### PenguinSubmesh::Render()

Submits the vertex buffer contained by the submesh. If a sprite of the same name as the assigned diffuse texture in the editor exists in the project, it will be used. The [Separate Texture Page](https://manual.yoyogames.com/Settings/Texture_Information/Texture_Pages.htm#:~:text=image%20illustrates%20this%3A-,Separate%20Texture%20Page,-Underneath%20those%20settings) option should be used for all of these sprites.

Vertex buffers will be submitted using the currently active shader. The currently active shader should be able to accept the vertex format the buffer was loaded with.