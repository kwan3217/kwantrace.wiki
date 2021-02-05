A Field is a function that takes a 3D vector as input, and returns an ND vector as output. There are many potential use-cases, but the first one I will talk about is pigment -- as discussed on that page, the color exists and can be evaluated at any point in 3D space, whether it is on the surface (and therefore visible) or not.

In terms of code, a Field is a class with a function call operator.