Maptalks uses symbol to style geometries, symbol is an object literal with style properties.

The style properties are inspired by [mapbox](http://www.mapbox.com)'s [cartoCSS](https://github.com/mapbox/carto).

A quick example:

```javascript
marker.setSymbol({
    'markerFile'  : 'foo.png',
    'markerWidth' : 40,
    'markerHeight' : 60
});
```

## Categories

Symbol's style properties are classified into the following categories:

* Marker
   * Image Marker
   * Vector Marker
   * Vector Path (SVG Path) Marker
   * Text Marker
* Polygons and Lines

Details of symbol style properties can be found in [[Symbol Reference|symbol-reference]].

## Symbol Types

### Basic Symbol

Basic symbol is a simple object literal with style properties from one category, e.g.

```javascript
marker.setSymbol({
    'markerFile'  : 'foo.png',
    'markerWidth' : 40,
    'markerHeight' : 60
});

polygon.setSymbol({
    'lineColor'    : '#000',
    'lineWidth'    : 3,
    'polygonFill'  : '#fff'
});
```

### Chord Symbol

Chord symbol is a symbol with style properties from multiple categories that will draw the geometry for multiple times, e.g.:

A polygon styled with polygons and lines style and text marker style.

```javascript
// A polygon with text "a polygon" in its center
polygon.setSymbol({
    'textName'     : 'a polygon',
    'textSize'     : 10,
    'textFill'     : '#fff',
    'lineColor'    : '#000',
    'lineWidth'    : 3,
    'polygonFill'  : '#fff'
});
```

**The order of style properties in a chord symbol will be ignored**.

### Composite Symbol

Composite Symbol is an array containing one or more simple/chord symbols, e.g.

A marker with a icon and a shadow icon:

```javascript
marker.setSymbol([
  {
    'markerFile'  : 'shadow.png',
    'markerWidth' : 20,
    'markerHeight' : 10
  },
  {
    'markerFile'  : 'foo.png',
    'markerWidth' : 40,
    'markerHeight' : 60
  }
]);
```

**The painting order** The last symbol will be painted on the top (The first one will be painted at the bottom).