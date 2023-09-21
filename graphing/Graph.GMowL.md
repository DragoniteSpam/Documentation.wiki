I had to really reach for this bird pun.

[![Get it on itch.io](https://img.itch.zone/aW1nLzEyNDU3OTcyLnBuZw==/315x250%23c/yg9LVH.png)](https://dragonite.itch.io/graphing-calculator)

GraphGMowL works by creating a wrapper class around the equation(s) that you want to graph. These create a surface and draw the graph onto it, which you can then do whatever you want with.

There are three kinds of graphs available: cartesian, [parametric](https://en.wikipedia.org/wiki/Parametric_equation), and [polar](https://en.wikipedia.org/wiki/Polar_coordinate_system). Each of them share some common properties, and have a few of their own.

The area shown in the graph is defined by a center point, and a width and height.

## Graph base class

You won't ever be instantiating these directly, but some of the shared properties and methods are sometimes relevant to you. 

## Properties

Graphs have a few writable properties. Normally I don't allow you to mess with the innards of my extensions directly but I've decided that when it comes to the visual properties it's okay.

There are a few different structs for each graph containing different drawing settings.

### style_back

The background of the graph. Only contains one member, `color`, defaulting to white.

### style_axis

The X and Y axes of the graph. `x` and `y` are the colors of the X and Y axes, defaulting to red and green. `thickness` is the thickness of the lines in pixels, defaulting to 2.

### style_grid

The inner grid. Each graph has major and minor subdivisions, and will show numeric labels. `major` and `minor` are the colors of the respective subdivisions, defaulting to gray and light gray. `enabled` will toggle the grid on or off entirely. `labels_enabled` will toggle the labels.

### style_line

How the lines are plotted. `color` is the color of the line, defaulting to black. `thickness` is the thickness of the line, in pixels. `filled` is whether each sampled point on the line is to be connected or not.

## Relevant Methods

### Graph::SetSize(width, height)

*Returns: itself*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| w              | real           | The width of the graph's surface |
| h              | real           | The height of the graph's surface |

This function will set the size of the surface that the graph will be drawn onto. If the graph has already been drawn, the old surface will be destroyed and replaced with this one. **Be mindful of that if you've saved a reference to the surface somewhere.**

### Graph::SetPosition(x, y)

*Returns: itself*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| x              | real           | The x coordinate at the center of the graph |
| y              | real           | The y coordinate at the center of the graph |

Sets the coordinate that the graph is centered on. If the graph has already been drawn, the old surface will be destroyed and replaced with this one. **Be mindful of that if you've saved a reference to the surface somewhere.**

### Graph::Draw()

*Returns: N/A*

Draws the graph. Ordinarily you don't have to call this on your own, unless you've changed the graph's style since the last time it was drawn.

### Graph::GetSurface(redraw = false)

*Returns: surface*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| redraw         | boolean        | Optional; set this to true if you want the graph to force a redraw (eg if your equation varies with some external parameter |

This function will return a surface containing the drawn graph. For efficiency purposes the graph won't be redrawn if it doesn't have to be, but if you would like to force it to be you can use the `redraw` parameter.

Exercise all of the usual cautions regarding surfaces with this. The surface itself will be managed by the `Graph` object and may be freed if it has to be redrawn, so if you want to save the image for later you should probably convert it to a sprite.

# Cartesian graph class

## GraphCartesian(f, width, height, x = 0, y = 0)

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| f              | function       | The function to evaluate; see below for details |
| w              | real           | The width of the graph's surface |
| h              | real           | The height of the graph's surface |
| x              | real           | The x coordinate at the center of the graph; defaults to 0 |
| y              | real           | The y coordinate at the center of the graph; defaults to 0 |

Create a graph using the cartesian coordinate system.

The function that it accepts should take an `x` parameter and return a `y` output. If you graduated eighth grade you know what these look like. For example:

    function(x) {
        return x + 1;
    }
    
    function(x) {
        return 5 * x + sqrt(x);
    }

When drawn, Cartesian graphs will have their values **sampled at every pixel.**

## Relevant Methods

### GraphCartesian::SetFunction(f)

*Returns: itself*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| f              | function       | The function to evaluate |

Sets the function that the graph will be drawn with. Forces a redraw.

# Parametric graph class

## GraphParametric(fx, fy, width, height, x = 0, y = 0)

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| fx             | function       | The function to evaluate on the X axis; see below for details |
| fy             | function       | The function to evaluate on the Y axis; see below for details |
| w              | real           | The width of the graph's surface |
| h              | real           | The height of the graph's surface |
| start          | real           | The starting value of `t` to sample from on the graph; defaults to -100 |
| finish         | real           | The ending value of `t` to sample from on the graph; defaults to 100 |
| step           | real           | The interval to sample from on the graph; defaults to 0.1 |
| x              | real           | The x coordinate at the center of the graph; defaults to 0 |
| y              | real           | The y coordinate at the center of the graph; defaults to 0 |

Create a graph using the parametric coordinate system.

Both functions that it accepts should take a `t` parameter and return an output for the respective axis. These are similar to functions in the Cartesian coordinate system, except functions are evaluated for both the X and Y axes using an independent `t` value.

When drawn, parametric graphs will have their values **sampled over a range with a given step size.** These values can be set in the constructor or at a later point.

## Relevant Methods

### GraphParametric::SetFunction(fx, fy)

*Returns: itself*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| fx             | function       | The function to evaluate on the X axis |
| fy             | function       | The function to evaluate on the Y axis |

Sets the functions that the graph will be drawn with. Forces a redraw.

### GraphParametric::SetRange(start, finish, step)

*Returns: itself*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| start          | real           | The starting value of `t` to sample from on the graph; defaults to the current start value |
| finish         | real           | The ending value of `t` to sample from on the graph; defaults to the current finish value |
| step           | real           | The interval to sample from on the graph; defaults to the current step size |

Changes the range and step size of the graph. Forces a redraw.

# Polar graph class

## GraphPolar(r, width, height, x = 0, y = 0)

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| r              | function       | The function to evaluate; see below for details |
| w              | real           | The width of the graph's surface |
| h              | real           | The height of the graph's surface |
| start          | real           | The starting value of `t` to sample from on the graph; defaults to 0 |
| finish         | real           | The ending value of `t` to sample from on the graph; defaults to `2 * pi` |
| step           | real           | The interval to sample from on the graph; defaults to 0.1 |
| x              | real           | The x coordinate at the center of the graph; defaults to 0 |
| y              | real           | The y coordinate at the center of the graph; defaults to 0 |

Create a graph using the polar coordinate system.

Polar coordinates work a bit differently from parametric or Cartesian coordinates. Here, the function returns a distance from the origin for each angle (`theta`) in a spiral. For example,

    function(theta) {
        return 1;
    }

will draw a circle centered around the origin with a radius of 1, while

    function(theta) {
        return theta;
    }

will draw a spiral out of the origin with an increasing radius.

Like parametric graphs, polar graphs will have their values **sampled over a range with a given step size.** These values can be set in the constructor or at a later point.

## Relevant Methods

### GraphParametric::SetFunction(r)

*Returns: itself*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| r              | function       | The function to evaluate |

Sets the functions that the graph will be drawn with. Forces a redraw.

### GraphParametric::SetRange(start, finish, step)

*Returns: itself*

| start          | real           | The starting value of `theta` to sample from on the graph; defaults to the current start value |
| finish         | real           | The ending value of `theta` to sample from on the graph; defaults to the current finish value |
| step           | real           | The interval to sample from on the graph; defaults to the current step size |

Changes the range and step size of the graph. Forces a redraw.

# Comments about math

If you remember high school algebra, you might remember some situations where these equations stop working as intended.

 - If a NaN or undefined shows up as the result of one of the functions, it won't be drawn. This means that functions that are undefined over certain ranges such as `sqrt(x)` when `x < 0` or `logn(x, n)` when `x <= 0` will be fine.
 - Infinities are also generally fine, but due to the fact that the points on the graph are sampled at discrete intervals you can start to have problems if discontinuities show up. At moderate levels of zoom the `tan(x)` function is drawn correctly, but if you zoom out you'll start to notice the discontinuous sections behaving badly. The same can also be true for piecewise functions with discontinuous sections, or non-discontinuous functions that appear to have infinite slopes at certain levels of zoom.

[[media/infinities.png]]

By a weird twist of fate, the day after I wrote the majority of this code I found some GML someone had written to [solve differentiable functions using Newton's method](https://github.com/adam-rumpf/game-maker-scripts/blob/master/scripts/_root_newton/_root_newton.gml) in GML. Anyway, Graph.GMowL will not solve equations for you, sorry.