The Lorikeet system is about as simple as it gets, with only one function that you generally need to call directly.

### lorikeet_set(palette_sprite, palette_index*, subimage*, shader*)

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| palette_sprite | sprite         | The palette sprite you want to make use of when drawing |
| palette_index  | real           | The horizontal row of the palette sprite that you would like to draw with; defaults to 0 for the top row |
| subimage       | integer        | The image index of the palette sprite that you wish to use; defaults to 0 |
| shader         | shader         | The shader you wish to use; defaults to shd_lorikeet (obviously) |

Sets the indexed color shader and any required uniforms and texture samplers. `palette_sprite` is the sprite asset that will be used as a palette, and ought to be comprised of one or more horizontal rows of pixels serving as the palette.

[[media/pal_duck.png]]

*An example color palette.*

You can store multiple palettes in a single image, and choose which palette to use with the `palette_index` argument. This will default to 0 for the first palette row if none is specified. Choosing a fractional value will interpolate the result between palette rows, and can be used to smoothly transition: `lorikeet_set(spr_palette, 0.5)` will yield colors blended 50% between the first and second palette rows, and `lorikeet_set(spr_palette, 1.75)` will yield colors blended 75% of the way between the second row and third row.

The `subimage` argument should be familiar to anyone who's ever drawn anything in GameMaker before and should be used if you have multiple subimages in the same sprite that you wish to use as palettes.

If you want to use the indexed color shader as part of another shader, you can specify which shader you want to draw with using the last `shader` argument. Read farther down for information on how to do that.

Once you have set the shader, anything you draw will be use the grayscale color value (specifically the red channel) as the index to look up a color in the palette. Combined with the palette above, this:

[[media/idx_duck.png]]

will be rendered as this:

[[media/spr_duck.png]]

### lorikeet_reset()

*Returns: N/A*

Resets the shader and returns to normal drawing. This function is identical to `shader_reset()` and the main reason I included it is because I like the symmetry.

# Performance

The Lorikeet shader itself is extremely fast, and only adds a small amount of code to the default shader. **However,** setting shader uniforms, and particular palette samplers, via `lorikeet_set()` counts as a batch break in the same way that functions such as `gpu_set_blendmode()` and `matrix_set()` do, and **calling the function with every sprite you draw will incur a heavy penalty on the CPU side.* `lorikeet_set()` should therefore be treated as any other batch breaking function, which means that code such as this:

    lorikeet_set(spr_palette_tree);
    with (obj_tree) {
        draw_sprite(spr_idx_tree, 0, self.x, self.y);
    }
    lorikeet_reset();

is potentially vastly more performant than this:

    with (obj_tree) {
        lorikeet_set(spr_palette_tree);
        draw_sprite(spr_idx_tree, 0, self.x, self.y);
        lorikeet_reset();
    }

# Extending the shader(s)