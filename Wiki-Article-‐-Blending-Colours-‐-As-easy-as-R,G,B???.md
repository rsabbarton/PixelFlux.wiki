# Blending Colours ‐ As easy as R,G,B???

As part of the new PixelBrush implementation I have been working on a better way to blend colours together in order to ensure that they appear correct in the sprite.  This isn't as easy as it sounds.  I have done some experimentation however and found a great way of explaining why you can't just mixy-matchy with the R,G,B numbers.

## Let's take a simple example...

Let's say we blend RED into GREEN?  Simple, there's no BLUE to worry about.

![image](https://github.com/rsabbarton/PixelFlux/assets/12117601/66c5d4c9-0eea-4066-9e2e-e217e8685134)

This image shows three colours.  Red on the left and Green on the right.  The colour in the middle (let's call it MUD) is exactly halfway between the two colours.  It is a mathematical mid-point.  127 red and 127 Green and still zero Blue.

Now take a look at this one.

![image](https://github.com/rsabbarton/PixelFlux/assets/12117601/9736db85-2a96-4468-8092-ad98ea346409)

Looks a lot smoother doesn't it.  It wasn't a difficult problem to understand but I found a good way to resolve it using some of my historical experience with 3D modelling.

Why does the second one look better or smoother than the first.  The answer can be found in a little bit of vector mathematics.  The reason the first one looks off is because the colour is darker in the middle than the colours either side.  If you plot Red (r) and Green (g) on a graph and draw a straight line between the the two colours (with 127,127) in the middle, this is what you see in the first example.

At the mid point, the (127,127) is closer to the origin that either of the original two colours on their own.  This makes the colour darker.  In Vector terms we call this the magnitude of the vector.

What we need isn't a straight line but a curve.  A circle around the origin where the magnitude is static.  Then, when we transition from red to green we get to a mid-point where the number isn't 127,127 but more like 190,190 to keep the magnitude of the colour the same.

The blending functions in the PixelBrush plugins use this method.  By treating the RGB as a Vector (x,y,z) we can calculate the magnitude, normalise and amplify colours in a more pleasing way than simple transition from one point to another.

## One Final Point - Transparency

These are not just RBG but RGBA values.  This means that we need to ensure we take note of the aplha part of each colour too as well as the opacity of the tool we are using to draw.  In short, the resulting opacity should not blend with the existing colour but add to it.  As you build different colours of different opacities the resulting opacity should always be higher until the colour if fully opaque and does not show any of the underlying layer.

