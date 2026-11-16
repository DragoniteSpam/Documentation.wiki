What's this, I didn't name something after a bird? Impossible! I couldn't find a good snow-themed bird name that I liked (and I've already used "Penguin" for something else) so I just named it like a five-year-old.

A long time ago one of my CS teachers mentioned writing a shader that dynamically adds snow texture to the top sides of rotated objects (usually rocks). Ever since then I've had a minor obsession with that idea, so I finally did one myself.

To get started, download the YYMP from the Itch page and import it into GameMaker (Tools > Import Local Package).

### Links

 - Snowy Snow can be found on Itch [here](https://dragonite.itch.io/snowy-snow)
 - If Yoyo ever fixes their marketplace I'll (probably) put it there too

Snowy Snow was written using **GameMaker Studio LTS 26.** It'll probably work in some of the older verions too but I haven't checked.

## Demo program

The demo program should give you a pretty good idea of what this is for.

[[media/demo.png]]

## API

There's not too much to this one.

I'm going to refer to the texture that you blend onto the objects as "snow," but you can use it for other things. Moss comes to mind; see the demo program.

### `snowy_snow_apply(shader)`

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| shader         | shader         | The shader that you would like to apply. The only default option is `shd_snowy_snow`. |

Enables the shader, and sets the appropriate shader uniforms. Use in place of `shader_set` unless you want to set the uniforms yourself, which probably won't be the best use of your time.

### `snowy_snow_color(color_x, color_y, color_z)`

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| color_x        | color          | The color that the X-axis texture is blended with. |
| color_y        | color          | The color that the Y-axis texture is blended with. |
| color_z        | color          | The color that the Z-axis texture is blended with. |

If you want to tint any of the three textures with some other color, you can use this function. This function mainly exists because I wanted to make a "yellow snow" joke.

### `snowy_snow_exponent(exponent)`

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| exponent       | real           | The exponent that the face normal is raised to in the triplanar mapping shader. |

The exponent determines how hard the cutoff is between faces. A low exponent means there will be a gradual blending between the textures. A high exponent means there will be a much harder cutoff. Generally, an exponent between about 6 and 10 usually looks best.

[[media/exponent.png|height=120]]

### `snowy_snow_scale(scale)`

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| scale          | real           | How much each of the textures should be scaled |

Use this function to scale the textures up or down. How you want to scale your textures is up to you. 

[[media/scale.png|height=120]]

### `snowy_snow_texture(texture_x, texture_y, texture_z)`

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| texture_x      | texture        | The texture that you would like to apply to the X axis. Note that this needs to be a texture, and not a sprite or surface resource. |
| texture_y      | texture        | The texture that you would like to apply to the Y axis. |
| texture_z      | texture        | The texture that you would like to apply to the Z axis. |

The textures you want to use on each axis. Triplanar mapping does not use the `gm_BaseTexture`, or in other words, whatever texture you `vertex_submit` your vertex buffer with.

[Polyhaven](https://polyhaven.com/) has a number of good ones (warning: 4k textures use a lot of memory).

### `snowy_snow_init()`

*Returns: N/A*

You don't really have to worry about this one.

## Extending the shader

This shader by default only computes the snow effect; it does not do things such as 3D lighting or other fancy effects. If you want to add anything of the sort yourself, there's a comment in the bottom of the fragment shader where you likely would want to do that.

## Credits

 - The chicken walking sprite was created by [@alemunin](https://twitter.com/alemunin)
 - The rock meshes in the demo are from [Medieval Village Environment](https://assetstore.unity.com/packages/3d/environments/fantasy/medieval-village-environment-121867) by Asset Maiden
 - The textures come from [70+ Stylized Textures](https://assetstore.unity.com/packages/2d/textures-materials/70-stylized-textures-bundle-rpg-environment-202065) by Blink
 - The skybox in the demo was created by [Spiney](https://opengameart.org/content/cloudy-skyboxes)
 - The iconigraphy is based on Snow by Loritas Aventura from the Noun Project
