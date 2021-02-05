The pigment of a primitive is the natural, intrinsic color of the object. The pigment itself, while only visible on a surface, is a fully three-dimensional property of the object, with a value at any point in space (inside, on surface, or outside). Imagine the object starts out as a huge block of colored clay, with each color swirled through the block.

![Swirled play-doh](https://i.ebayimg.com/images/g/hkUAAOSwy6dd6bHj/s-l300.jpg)

 Then imagine all the clay outside of the object is shaved away. You can see the color on the surface. However, even though you can't see it, the object still has color inside of itself, and it used to have color outside of itself.


We model pigment then as a [[Field]] with a 3D vector input, and a 5D vector output. The elements of the vector are:

 * Red
 * Green
 * Blue
 * Filter
 * Transmit

I don't quite understand how Filter and Transmit work yet, so I won't implement them yet. For now we will treat all colors as 100% opaque, again like a block of modeling clay.

