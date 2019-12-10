## 3D Carousel Menu Script

This is a variation of 3D Carousel.
Transitions are visible, speed can be
changed. It is responsive, though
you will have to reload the page.

> _Definition:_ 3D carousel menu is a 3D carousel where all images can be seen without adjusting opacity.

If you want to create this script by
your own, follow these steps:
1. Create item class. Give it function moveTo x; Give it all attributes from img
2. Create carousel class.
3. Calculate constant of center of carousel.
4. Create rotate item and render functions. Formula for rotate item:
x = centerX + scale * ((cos(currentRotation) * xRadius) - (widthOfImg * 0.5)
y = centerY + (scale * sin(currentRotation) * yRadius)
5. Create helper functions like floatIndex and nearestIndex.
6. Add event listeners for buttons.
7. Create initialization function that creates items.
8. Specify carousel options.
9. Create carousel object.

Notes:
* To specify settings you should go into script
* You may need to reload page in library, and wrap with onload in real project

[Preview](https://yuravolk.github.io/Js-Library-Preview/#Responsive3DCarouselMenuonJS)