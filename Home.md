SDCurve.js is a library built to make subdivision curves easy to create, interact with, and use in visualizations.

## Setup and Creative a Curve (`new SDCurve()`)

Download sdcurve.js from the Github repository and include it in your HTML or project file: https://github.com/rpusch/sdcurve.js/

An SDCurve must be initialized with an array of control points that will define the curve. Each point is a map with `x` and `y` fields.

`var pts = [{x:0,y:0}, {x:200,y:200}];`

To create a SDCurve, call the `new SDCurve` constructor and provide a map as the argument. At minimum, the `points` field must be filled.

    var myCurve = new SDCurve({
                    points: pts
                  });

You can optionally specify more information about the curve by providing more fields in this map. The following fields are accepted. If these fields are not provided, they will be given a default value.

* `resolution` (integer): The number of subdivision steps. Not very many subdivision steps are needed to produce a visually pleasing curve. (default: 5)
* `type` (string): The curve scheme used, which determines the final shape of the curve. Accepted values are `"bspline"`, `"bezier"`, `"interpolating"` (the Dyn-Levin subdivision scheme), and `"catmull-rom"`. (default: `"bspline"`)
* `open` (boolean): If true, the curve will interpolate the endpoints. If false, the curve will be a closed loop. (default: true)
* `degree` (integer): If `"bspline"` is the curve type, this determines the degree of the B-spline curve. Has no effect for any other curve type. (default: 2, i.e., quadratic)
* `catmullAlpha` (float): If `"catmull-rom"` is the curve type, this determines the alpha parameter for the Catmull-Rom creation process. Set the value to 0 for a uniform spline, 0.5 for a centripetal spline, or 1 for a chordal spline. Changes the shape of the curve, especially if control points are close together. Has no effect for any other curve type. (default: 0.5)

To change these properties on an existing curve, or to query the value of these properties, the following functions exist: `resolution()`, `type()`, `open()`, `degree()`, `catmullAlpha()`. These functions accept an argument which will change the value of the curve's property and recompute the curve as needed, and will also return the current value.

## Drawing a Curve (`curve()`)

To access the curve points, call the `curve()` function on an existing curve object. `curve()` returns an array of maps, which contain the curve points themselves (under each `point` field) as well as information on how each curve point was calculated (under each `weights` field). 

To draw the curve using D3, include the d3.js library and then simply use D3's built-in `line()` function in this way:

    var lineFunction = d3.svg.line()
		         .x(function(d) { return d.point.x; })
		         .y(function(d) { return d.point.y; })
		         .interpolate("linear");

Then, the curve can be drawn to any SVG element by specifying `lineFunction(myCurve.curve())` to the `d` attribute of a path.

Here are some example curves showing the various curve types.

(Images here)

## Interacting with the Curve

more here