**Shadow Chickens** is an extended version of my [[3D lighting shaders|Chickens]]. It handles the same basic diffuse lighting calculations, but can also make use of a shadowmap to, uhh, cast shadows.

### What's Included

 - All of the stuff which Luminous Chickens includes: light types, ambient light, fog, etc
 - Render the scene to a shadowmap which can then be added to the lighting shader to mask out regions hidden from direct sun
 - Filter shadows to soften hard edges, feather out shadows towards the boundary of the shadowmap
 - Works on Windows and Linux whenever I get around to testing it; html5 is cursed

[[media/shadow.png]]

### Documentation

The documentation for **Shadow Chickens** can be found on the following pages:

 - [[Main API Functions|ChickenShadowFunctions]]
 - [[About Shadowmaps|ChickenShadowLighting]]

### Links

 - The project can be found on itch.io [here](https://dragonite.itch.io/shadows). It's a paid asset, priced at $5, much like Cartoon Chickens. (Luminous Chickens itself is still free.)

## Notes

 - Knowledge of how 3D lighting works is strongly recommended. See the [[About Lighting|ChickenLighting]] page.
 - Knowledge of how shadowmaps work is also extremely useful to have, though not required. See the [[About Lighting|ChickenShadowLighting]] page. (Learning how to write these yourself is a pretty good way around the price tag, if you don't want to pay.)

## Credits

 - The chicken icon and walking sprite was created by [@alemunin](https://twitter.com/alemunin)
 - The skybox and 3D meshes in the demo were created by the excellent [synty studios](https://syntystore.com/)
 - The planet image maps came from somewhere on [NASA's Jet Propulsion Laboratory gallery](https://www.jpl.nasa.gov/)