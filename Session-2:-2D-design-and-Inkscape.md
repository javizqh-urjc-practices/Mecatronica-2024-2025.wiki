# SVG in VS-Code

I'm viewing the SVG in visual with the [SVG Preview](https://marketplace.visualstudio.com/items?itemName=SimonSiefke.svg-preview) extension.

## Examples

In the svg tag at the beggining and end of the file there are some attributes needed:

*  xmlns: Url used as the xml namespace
*  width: Width of the svg in px
*  heihgt: Height of the svg in px

```svg
<svg width="300" height="130" xmlns="http://www.w3.org/2000/svg">
</svg>
```

### Rectangle

The xml tag is:

```svg
<rect/>
```

For a rectangle the attributes needed are:

*  width: Width of the rectangle in px
*  height: Height of the rectangle in px
*  x: Position in the x axis of the top left corner of the rectangle in px
*  y: Position in the y axis of the top left corner of the rectangle in px
*  fill: Color of the interior of the shape

```svg
<rect width="200" height="100" x="10" y="10" fill="blue" />
```

Add image

### Rectangle with rounded corners

For a rectangle with rounded corners the attributes needed are the same as the rectangle adding the next one:

*  rx: Corner rounding radius

```svg
<rect width="200" height="100" x="10" y="10" rx="20" fill="blue" />
```

Add image

### Circle

The xml tag is:

```svg
<circle/>
```

For a circle the attributes needed are:

*  r: Radius of the circle in px
*  cx: Position in the x axis of the center of the circle in px
*  cy: Position in the y axis of the center of the circle in px
*  fill: Color of the interior of the shape

```svg
<circle cx="50" cy="50" r="45" fill="yellow" />
```

Add image

### Ellipse

The xml tag is:

```svg
<ellipse/>
```

For a ellipse the attributes needed are:

*  rx: Radius of the horizontal part of the ellipse in px
*  ry: Radius of the vertical part of the ellipse in px
*  cx: Position in the x axis of the center of the ellipse in px
*  cy: Position in the y axis of the center of the ellipse in px
*  fill: Color of the interior of the shape

```svg
<ellipse rx="100" ry="50" cx="120" cy="80" fill="orange"/>
```

Add image

### Line

The xml tag is:

```svg
<line/>
```

For a line the attributes needed are:

*  x1: Position in the x axis of the starting point of the line in px
*  y1: Position in the y axis of the starting point of the line in px
*  x2: Position in the x axis of the ending point of the line in px
*  y2: Position in the y axis of the ending point of the line in px
*  stroke: Color of the stroke

```svg
<line x1="0" y1="0" x2="300" y2="200" stroke="red" />
```

Add image

### Polygon

The xml tag is:

```svg
<polygon/>
```

For a polygon the attributes needed are:

*  points: Array of points of the polygon following the standard of `x1,y1 x2,y2`
*  fill: Color of the interior of the shape
*  stroke: Color of the stroke

```svg
<polygon points="10,10 100,10 50,150" fill="blue" stroke="red" />
```

Add image