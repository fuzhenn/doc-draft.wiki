Maptalks's symbol system is inspired by [CartoCSS](https://github.com/mapbox/carto/) and also lends some data types from [mapbox-gl-style-spec](https://www.mapbox.com/mapbox-gl-style-spec/).

> This reference contains content from [CartoCSS Documentation](https://github.com/mapbox/carto/blob/master/docs/latest.md) which is licensed with [Apache 2.0](https://github.com/mapbox/carto/blob/master/LICENSE). 

## Contents

1. [A List](#list)
2. [Rules of Symbol Categories and Geometry Types](#rules-of-symbol-categories-and-geometry-types)
3. [Symbol Properties](#symbol-properties)
    * [All](#all)
    * [Marker Common Properties](#marker-common-properties)
    * [Image Marker](#image-marker)
    * [Vector Marker](#vector-marker)
    * [Text](#text)
    * [Polygons and Lines](#polygons-and-lines)
4. [Data Types](#data-types)
    * [Color](#color)
    * [Function](#function)

# List

The following is a complete list of the symbol properties.

* opacity

<div>
<table>
  <tbody>
    <tr style="align:center;">
        <th>Marker</th>
        <th>Text</th>
        <th>Polygons and Lines</th>        
    </tr>
    <tr>
        <td>
          <ul>
           <li> markerOpacity </li>
           <li> markerWidth </li>
           <li> markerHeight </li>
           <li> markerDx </li>
           <li> markerDy </li>
           <li> markerPlacement </li>
           <li> markerRotation </li>
          </ul>
          <ul>
            <li>markerFile</li>
          </ul>
          <ul>
            <li>markerType</li>
            <li>markerFill</li>
            <li>markerFillPatternFile</li>
            <li>markerFillOpacity</li>
            <li>markerLineColor</li>
            <li>markerLineWidth</li>
            <li>markerLineOpacity</li>
            <li>markerLineDasharray</li>
            <li>markerLinePatternFile</li>
          </ul>
          <ul>
            <li>markerPath</li>
            <li>markerPathWidth</li>
            <li>markerPathHeight</li>
          </ul>
        </td>
        <td>
          <ul>
            <li>textPlacement</li>
            <li>textFaceName</li>
            <li>textFont</li>
            <li>textWeight</li>
            <li>textStyle</li>
            <li>textSize</li>
            <li>textFill</li>
            <li>textOpacity</li>
            <li>textHaloFill</li>
            <li>textHaloRadius</li>
            <li>textHaloOpacity</li>
            <li>textWrapWidth</li>
            <li>textWrapCharacter</li>
            <li>textLineSpacing</li>
            <li>textHorizontalAlignment</li>
            <li>textVerticalAlignment</li>
            <li>textAlign</li>
            <li>textDx</li>
            <li>textDy</li>
          </ul>
        </td>
        <td>
          <ul>
            <li>lineColor</li>
            <li>lineWidth</li>
            <li>lineDasharray</li>
            <li>lineOpacity</li>
            <li>lineJoin</li>
            <li>lineCap</li>
            <li>linePatternFile</li>
          </ul>
          <ul>
            <li>polygonFill</li>
            <li>polygonOpacity</li>            
            <li>polygonPatternFile</li>
          </ul>
        </td>
    </tr>
  </tbody>
</table>
</div>

# Rules of Symbol Categories and Geometry Types

<div>
<table>
  <tbody>
    <tr style="align:center;">
        <th>Categories</th>
        <th>Can be applied to</th>                
    </tr>
    <tr>
        <td>Marker</td>
        <td>Markers, Polygons, Lines</td> 
    </tr>
    <tr>
        <td>Text</td>
        <td>Markers, Polygons, Lines</td> 
    </tr>
    <tr>
        <td>Line</td>
        <td>Polygons, Lines</td> 
    </tr>
    <tr>
        <td>Polygon</td>
        <td>Polygons</td> 
    </tr>
  </tbody>
</table>
</div>

# Symbol Properties

## All

##### opacity ``number``

Default Value : ``1``

The overall opacity of the geometry.

## Marker Common Properties

##### markerOpacity ``Number``

Default Value: ``1`` (The stroke-opacity and fill-opacity of the marker.)

The overall opacity of the marker.

***

##### markerWidth ``float``

Default Value: ``10`` for Vector Marker and ``none`` for others

The width of the marker.

***

##### markerHeight ``float``

Default Value: ``10`` for Vector Marker and ``none`` for others

The height of the marker.

***

##### markerDx ``float``

Default Value: ``0`` _(Marker will not be displaced.)_

Displace marker by fixed amount, in pixels, +/- along the X axis. A positive value will shift the marker right.

***

##### markerDy ``float``

Default Value: ``0`` _(Marker will not be displaced.)_

Displace marker by fixed amount, in pixels, +/- along the Y axis. A positive value will shift the marker down.

***

##### markerPlacement ``keyword``

``point vertex line vertex-first vertex-last``

Default Value: ``point`` _(Place markers at the center point (centroid) of the geometry.)_

Attempt to place markers on a point, in the center of a polygon, or if markerPlacement:line, then multiple times along a line. Vertex places on the vertexes of polygons or lines. The 'vertex-first' and 'vertex-last' options can be used to place markers at the first or last vertex of lines or polygons.

***

##### markerRotation ``float``

Default Value : ``none`` _(Marker will not rotate)_

The degree that marker rotates around marker's placing point. The rotation begins at right side of X-axis (0 degree) and is in a counterclockwise direction.

## Image Marker

##### markerFile ``string``

Default Value: ``none``

A file that this marker shows at each placement. If no file is given, it may throw an error of failing to create any symbolizer. 

Values of ``markerFile`` can be anything that HTML Image element supported:
* URL: ``http://www.foo.com/foo.png`` or ``images/foo.png``
* Base64: A png: ``data:image/png;base64,iVBORw0..`` or a SVG: ``data:image/svg+xml;base64,PD94bWwgdm..``

## Vector Marker

##### markerType ``keyword``

``ellipse cross x diamond bar square triangle pin pie``

Default Value: ``ellipse`` _(The marker shape is an ellipse.)_

The vector marker's shape.

***

##### markerFill ``color``

Default Value: ``blue`` _(The marker fill color is blue.)_

The color of the area of the marker.

***

##### markerFillPatternFile  ``string``

Default Value: ``none``

Image to use as a repeated pattern fill within a marker. Any format that HTML Image can accept.

***

##### markerFillOpacity ``float``

Default Value: ``1`` _(Color is fully opaque.)_

The fill opacity of the marker.

***

##### markerLineColor ``color``

Default Value: ``black`` _(The marker will be drawn with a black outline.)_

The color of the stroke around the marker.

***

##### markerLineWidth ``float``

Default Value: ``1`` _(The marker will be drawn with an outline of 1 pixels wide.)_

The width of the stroke around the marker, in pixels. This is positioned on the boundary, so high values can cover the area itself.

***

##### markerLineOpacity ``float``

Default Value: ``1`` _(Color is fully opaque.)_

The opacity of marker's stroke.

***

##### markerLineDasharray ``numbers``

Default Value: ``none`` _(The line will be drawn without dashes.)_

A pair of length values [a,b], where (a) is the dash length and (b) is the gap length respectively. More than two values are supported for more complex patterns.

***

##### markerLinePatternFile  ``string``

Default Value: ``none``

An image file to be repeated and warped along marker's line. Any format that HTML Image can accept.

***

##### markerPath ``string|object|objects``

Default Value: ''none``

A SVG path or pathes to define the marker's shape, if set it will override **markerType**. Possible values:
* Path string: 

    ```M8 23l0 0 0 0 0 0 0 0 0 0c-4,-5 -8,-10 -8,-14 0,-5 4,-9 8,-9l0 0 0 0c4,0 8,4 8,9 0,4 -4,9 -8,14z M5,9 a3,3 0,1,0,0,-0.9Z```

* A Path Object with Style Properties (same with SVG): 

    ```javascript
        {
            'path' : 'M8 23l0 0 0 0 0 0 0 0 0 0c-4,-5 -8,-10 -8,-14 0,-5 4,-9 8,-9l0 0 0 0c4,0 8,4 8,9 0,4 -4,9 -8,14z M5,9 a3,3 0,1,0,0,-0.9Z',
            'fill' : '#DE3333',
            'stroke' : '#000'
        }
    ```

* An Array of Path Objects: 

    ```javascript
    [
        {transform:"matrix(1,0,0,1,200,200)", path:"M-122.304 84.285C-122.304 84.285 -122.203 86.179 -123.027 86.16C-123.851 86.141 -140.305 38.066 -160.833 40.309C-160.833 40.309 -143.05 32.956 -122.304 84.285z","stroke-width":"0.172",stroke:"#000",fill:"#fff"},
        {transform:"matrix(1,0,0,1,200,200)", path:"M-118.774 81.262C-118.774 81.262 -119.323 83.078 -120.092 82.779C-120.86 82.481 -119.977 31.675 -140.043 26.801C-140.043 26.801 -120.82 25.937 -118.774 81.262z","stroke-width":"0.172",stroke:"#000",fill:"#fff"}
    ]
    ```

***

##### markerPathWidth ``float``

Default Value: ``80`` _(The markerPath's width is 10 pixels.)_

Applied to **markerPath**, width property of the generated SVG element, like the width in ``<svg xmlns="http://www.w3.org/2000/svg" xml:space="preserve" width="6.9956" height="8.9987"``

***

##### markerPathHeight ``float``

Default Value: ``80``

Applied to **markerPath**, height property of the generated SVG element, like the height in ``<svg xmlns="http://www.w3.org/2000/svg" xml:space="preserve" width="6.9956" height="8.9987"``

## Text

##### textPlacement ``keyword``

``point vertex line vertex-first vertex-last``

Default Value: point _(One text will be placed per geometry.)_

How this label should be placed. Point placement places one label on top of a point geometry and at the centroid of a polygon or the middle point of a line, line places along lines multiple times per feature, vertex places on the vertexes of polygons, and 'vertex-first' and 'vertex-last' options can be used to place labels at the first or last vertex of lines or polygons.

***

##### textFaceName ``string``

Default Value: ``monospace``

Font name and style to render a label in.
```javascript
symbol.textFaceName = '"microsoft yahei"';
```

***

##### textFont ``string``

Default Value: ``none``

Same as the [CSS font property](https://developer.mozilla.org/en-US/docs/Web/CSS/font), defines the font family, boldness, size, and the style of the text, if set it will override **textFaceName**.
```javascript
/* style | variant | weight | stretch | size/line-height | family */
symbol.textFont = 'italic small-caps bolder condensed 16px/3 cursive';
```

***

##### textWeight ``keyword``

``normal bold bolder lighter 100 200 300 400 500 600 700 800 900``

Default Value : ``normal``

Same as the CSS font-weight, Specifies the font weight.

***

##### textStyle ``keyword``

``normal italic oblique``

Default Value : ``normal``

Same as the CSS font-style, Specifies the font style.

***

##### textSize ``number``

Default Value : 10 _(Font size of 10 will be used to render text.)_

Text size in pixels.

***

##### textFill ``color``

Default Value : '#000' _(The text will be rendered black.)_

Specifies the color for the text.

***

##### textOpacity ``number``

Default Value : ``1`` _(Fully opaque.)_

A number from 0 to 1 specifying the opacity for the text.

***

##### textHaloFill ``color``

Default Value : ``#fff`` _(The halo will be rendered white.)_

Specifies the color of the halo around the text.

***

##### textHaloRadius ``number``

Default Value: ``0`` _(no halo.)_

Specify the radius of the halo in pixels.

***

##### textHaloOpacity ``float``

Default Value: ``1`` _(Fully opaque.)_

A number from 0 to 1 specifying the opacity for the text halo.

***

##### textWrapWidth ``unsigned``

Default Value: ``0`` _(Text will not be wrapped.)_

Length of a chunk of text in pixels before wrapping text. If set to zero, text doesn't wrap.

***

##### textWrapCharacter ``string``

Default Value: ``none`` _(Lines will be wrapped when whitespace is encountered.)_

Use this character to wrap long text, e.g. ```'\n'```

***

##### textLineSpacing ``unsigned``

Default Value: ``0`` _(The default font spacing will be used.)

Vertical spacing adjustment between lines in pixels.

***


##### textHorizontalAlignment ``keyword``

``left middle right``

Default Value: ``middle``

The text's horizontal alignment from it's centerpoint. 

***

##### textVerticalAlignment ``keyword``

``top middle bottom``

Default Value: ``middle``

Position of label relative to point position.

***

##### textAlign ``keyword``

``left right center``

Default Value: ``center``

Define how text is justified.

***

##### textDx ``float``

Default Value: ``0`` _(Text will not be displaced.)_

Displace text by fixed amount, in pixels, +/- along the X axis. 

***

##### textDy ``float``

Default Value: ``0`` _(Text will not be displaced.)_

Displace text by fixed amount, in pixels, +/- along the Y axis. 

## Polygons and Lines

##### lineColor ``color``

Default Value: ``black`` _(black and fully opaque (alpha = 1), same as rgb(0,0,0) or rgba(0,0,0,1).)_

The color of a drawn line.

***

##### lineWidth ``float``

Default Value: 1 (The line will be rendered 1 pixel wide.)

The width of a line in pixels.

***

##### lineDasharray `numbers`

Default Value: ``none``
_(The line will be drawn without dashes.)_

A pair of length values [a,b], where (a) is the dash length and (b) is the gap length respectively. More than two values are supported for more complex patterns.

***


##### lineOpacity `float`



Default Value: ``1``
_(Color is fully opaque.)_

The opacity of a line.
* * *

##### lineJoin `keyword`
`miter``miter-revert``round``bevel`


Default Value: miter
_(The line joins will be rendered using a miter look.)_

The behavior of lines when joining.
* * *

##### lineCap `keyword`
`butt``round``square`


Default Value: butt
_(The line endings will be rendered using a butt look.)_

The display of line endings.
* * *
##### linePatternFile `string`



Default Value: none


An image file to be repeated and warped along a line. Any format that HTML Image can accept.
* * *

##### polygonFill `color`



Default Value: The color white will be used for fill.

Fill color to assign to a polygon.

* * *

##### polygonOpacity `float`



Default Value: ``1``
_(Color is fully opaque.)_

The opacity of the polygon.
* * *

##### polygonPatternFile `uri`



Default Value: none


Image to use as a repeated pattern fill within a polygon.  Any format that HTML Image can accept.
* * *

# Data Types

### Color

Possible values of color:

* HTML-style hex values, rgb, rgba, hsl, and hsla. Predefined HTML colors names, like yellow and blue, are also permitted.
```javascript
{
  "lineColor": "#ff0",
  "lineColor": "#ffff00",
  "lineColor": "rgb(255, 255, 0)",
  "lineColor": "rgba(255, 255, 0, 1)",
  "lineColor": "hsl(100, 50%, 50%)",
  "lineColor": "hsla(100, 50%, 50%, 1)",
  "lineColor": "yellow"
}
```

* Gradient color, like it in Canvas, can be either linear gradient color or radial gradient color, the form of gradient color is a JSON object with type, places and color stops:

```javascript
{
    /**
    * Type of the gradient color
    * optional
    * possible values : linear | radial
    * default value: linear
    */
    type : 'linear', 
    /**
    * optional
    * default value:
    *   linear : [0, 0, 1, 0],
    *   radial : [0.5, 0.5, 1, 0.5, 0.5, 0]
    * Places of gradient.
    * For linear gradient: [x0, y0, x1, y1]
    *   x0 The x axis of the coordinate of the start point, a ratio (from 0 to 1) of geometry's width from left to right, e.g. 0.5 for the middle
    *   y0 The y axis of the coordinate of the start point, a ratio (from 0 to 1) of geometry's height from top to bottom, e.g. 1 for the bottom
    *   x1 The x axis of the coordinate of the end point.
    *   y1 The y axis of the coordinate of the end point.
    * ---------------
    * For radial gradient: [x0, y0, r0, x1, y1, r1]
    *   x0 The x axis of the coordinate of the start circle, a ratio (from 0 to 1) of geometry's width from left to right, e.g. 0.5 for the middle
    *   y0 The y axis of the coordinate of the start circle, a ratio (from 0 to 1) of geometry's height from top to bottom, e.g. 1 for the bottom
    *   r0 The radius of the start circle, a ratio (from 0 to 1) of geometry's width, e.g. 0.5 to be half of the geometry's width
    *   x1 The x axis of the coordinate of the end circle.
    *   y1 The y axis of the coordinate of the end circle.
    *   r1 The radius of the end circle.
    */
    places : [0, 0, 1, 0], 
    /**
    * Color stops, an array of number pairs([offset, color])
    * required
    * Same as Canvas's color stops:
    * https://developer.mozilla.org/en-US/docs/Web/API/CanvasGradient/addColorStop
    */
    colorStops : [
        [0.00, 'rgba(255, 0, 0, 1)'],
        [1 / 4, 'orange'],
        [2 / 4, 'green'],
        [3 / 4, 'aqua'],
        [1.00, 'white']
    ]
}
```

### Function

Value of All the symbol properties can be set to be a data type of function.

Function is a data type derived from [mapbox-gl-style](https://www.mapbox.com/mapbox-gl-style-spec/) (version 0.18.0 with additional support of "identity"), as it defines:

> A function allow you to make the appearance of a map feature change with the current zoom level and/or the feature's properties.

You can find more in the [spec](https://www.mapbox.com/mapbox-gl-style-spec/#types-function).