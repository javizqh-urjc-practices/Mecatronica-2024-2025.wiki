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

![Example 1](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session2/Ex1.png)

### Rectangle with rounded corners

For a rectangle with rounded corners the attributes needed are the same as the rectangle adding the next one:

*  rx: Corner rounding radius

```svg
<rect width="200" height="100" x="10" y="10" rx="20" fill="blue" />
```

![Example 2](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session2/Ex2.png)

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

![Example 3](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session2/Ex3.png)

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

![Example 4](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session2/Ex4.png)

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

![Example 5](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session2/Ex5.png)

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

![Example 6](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session2/Ex6.png)

### Polyline

The xml tag is:

```svg
<polyline/>
```

For a polyline the attributes needed are:

*  points: Array of lines of the polyline following the standard of `x1start,y1start x1end,y1end`
*  fill: Color of the interior of the shape
*  stroke: Color of the stroke

```svg
   <polyline points="0,0 50,150 100,75 150,50 200,140 250,140" 
     fill="none" stroke="green"/>
```

![Example 7](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session2/Ex7.png)

### Text

The xml tag is:

```svg
<text/>
```

For a rectangle the attributes needed are:

*  x: Position in the x axis of the top left corner of the text in px
*  y: Position in the y axis of the top left corner of the text in px
*  fill: Color of the interior of the text

```svg
  <text x="50" y="100" fill="green">¡SVG a tope!</text>
```

![Example 8](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session2/Ex8.png)

### Multiple objects

Add multiple ones inside the svg tag like the following: 

```svg
    <!-- Rectángulo y texto -->
    <text x="10" y="50" fill="white">Rectangulo</text>
    <rect x="10" y="100" width="40" height="20" fill="green" />

    <!-- Circulo y texto -->
    <text x="150" y="50" fill="white">Circulo</text>  
    <circle cx="170" cy="100" r="10"  fill="red" />
```

![Example 9](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session2/Ex9.png)

### Animations

The xml tag is:

```svg
<animate/>
```

The animation tag must be called inside a shape, text or another tag.

For an animation the attributes needed are:

*  attributeName: Attribute name to animate
*  begin: Start of the animation, in seconds
*  dur: Duration of the animations, in seconds
*  from: Starting value for the attribute specified in attributeName
*  to: End value for the attribute specified in attributeName
*  repeatCount: Number of iterations before stop of animations, can be **'indefinite'**

```svg
  <circle cx="50" cy="50" r="5" fill="red" >
    <animate
      attributeName="cx"
      begin="0s"
      dur="2s"
      from="50"
      to="200"
      repeatCount="indefinite" />
  </circle>
```

![Example 10](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/videos/session2/Ex10gif.gif)

## Inkscape

The version I'm using is the 1.3.2 from flathub

### Creating a rectangle in Inkscape

Here are 2 examples, the first one in the default SVG and another one in plain SVG:

* ![Default SVG](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session2/Inkscape%20ex/rectangle.svg)
* ![Plain SVG](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session2/Inkscape%20ex/rectangle2.svg)

### Challenges

#### Creating a robot

#### Creating a squared chain

#### Creating a hollow rounded chain

#### Creating objects