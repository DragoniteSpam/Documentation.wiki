The following are the list of functions used with Toon Chickens. It's designed to be very similar to the base [[Luminous Chickens|Chickens]] extension.

### cluck_apply(shader)

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| shader         | shader         | The Luminous Chicken shader you wish to enable |

`cluck_apply` is an existing function, but there are now two new shaders you may use with it: `shd_cluck_toon` and `shd_cluck_toon_outline`. As the names imply, `shd_cluck_toon` is a toon shader, and `shd_cluck_toon_outline` is a toon shader that also draws an outline. More on that later.

### cluck_set_toon_ramp(sprite)

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| sprite         | sprite         | A sprite resource to use as the toon shader's ramp texture |

Use this function to set the ramp texture used by the toon shader. See the [[About Toon Shaders|ChickenToonLighting]] page for a series of videos on how these work.

Normally, that would be a small, stepwise sprite like this:

[[media/ramp.png]]

(Make sure that the sprite is stored on its own texture page in GameMaker.)

You can use other ramp textures to adjust the lighting, though. I'm a fan of using both dimensions of the toon shader sampler to simulate effects like day/night color adjustment.

[[media/ramp2d.png]]

### cluck_set_toon_time(time)

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| time           | number (0 to 1)| A number between 0 and 1, used to determine which vertical scan line on the toon shader ramp texture to sample from |

Determine where on the vertical axis of the ramp texture to sample from. Cycling a value between 0 and 1 on the second image shown above will create something akin to a day/night lighting effect. You can also use this value for other in-game effects, not only time.

### cluck_set_toon_outline_color(color)

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| color          | color          | The color of the outline |

Use this function to set the color of the outline used with `shd_cluck_toon_outline`.

This will have no effect with `shd_cluck_toon`.

### cluck_set_toon_outline_strength(strength)

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| strength       | number (0 to 1)| The strength of the outline |

Use this function to set the strength (i.e. the transparency) of the outline used with `shd_cluck_toon_outline`. It will have no effect with `shd_cluck_toon_outline`. A strength of 0 will mean the outline is not visible, and a strength of 1 will mean the outline is fully opaque.

This will have no effect with `shd_cluck_toon`.

### cluck_apply_post(shader)

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| shader         | shader         | The Luminous Chicken shader you wish to apply post-processing effects for |

Due to the way outlines are calculated, you **must** disable the Application Surface and draw it manually in the Post Draw event in order for the outlines to appear. (You can use [application_surface_draw_enable](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Surfaces/application_surface_draw_enable.htm) for this, but `cluck_apply` will disable the automatic drawing of the application surface if using a shader which requires a bit of post-processing.)

Simply call this function in the Post Draw event, or wherever you plan to draw your application surface, and pass it the shader you drew the world with. Right now, the only shader this will have an effect with is `shd_cluck_toon_outline`, but future lighting shader libraries I write may make use of this as well.

Ordinarily you can draw a 3D scene using multiple shader types, but doing so may cause unexpected things to happen when outlines are involved. You have been warned.

See also: [deferred rendering](https://gamedevelopment.tutsplus.com/articles/forward-rendering-vs-deferred-rendering--gamedev-12342)