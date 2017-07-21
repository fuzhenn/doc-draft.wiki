[GeoJSON](http://www.geojson.org) is a format for encoding a variety of geographic data structures. It is widely supported and can be used to exchange data across platforms.

## Contents
* [GeoJSON to maptalks Geometry](#geojson-to-maptalks-geometry)
* [maptalks Geometry to GeoJSON](#maptalks-geometry-to-geojson)
* [Load GeoJSON with VectorLayer](#load-geojson-with-vectorlayer)
* [Useful Utilities](#useful-utilities)
  * [Load GeoJSON](#load-geojson)
  * [Coordinates Conversion](#coordinates-conversion)

## GeoJSON to maptalks Geometry

A utility class named maptalks.GeoJSON is used to convert geoJSON objects to maptalks geometries.

* A GeoJSON geometry or a geoJSON feature will be converted to a maptalks Geometry instance.

    ```javascript
    var marker = maptalks.GeoJSON.toGeometry({ 
            "type": "Point", "coordinates": [100.0, 0.0] 
    });

    var polygon = maptalks.GeoJSON.toGeometry({
            "type": "Polygon",
            "coordinates": [
                [[100.0, 0.0], [101.0, 0.0], [101.0, 1.0], [100.0, 1.0], [100.0, 0.0]]
            ]
        });

    var multiPolygon = maptalks.GeoJSON.toGeometry({
        "type": "Feature",
        "geometry": {
            "type": "MultiPolygon",
            "coordinates": [
              [
                [[102.0, 2.0], [103.0, 2.0], [103.0, 3.0], [102.0, 3.0], [102.0, 2.0]]
              ],
              [
                [[100.0, 0.0], [101.0, 0.0], [101.0, 1.0], [100.0, 1.0], [100.0, 0.0]],
                [[100.2, 0.2], [100.8, 0.2], [100.8, 0.8], [100.2, 0.8], [100.2, 0.2]]
              ]
            ]
        },
        "properties": {"prop0": "value0"}
    });
    ```
* A GeoJSON FeatureCollection will be converted to an array of geometries

   ```javascript 
   var collection = {
          "type": "FeatureCollection",
          "features": [
              { "type": "Feature",
                "geometry": {"type": "Point", "coordinates": [102.0, 0.5]},
                "properties": {"prop0": "value0"}
               },
               { "type": "Feature",
                 "geometry": {
                     "type": "LineString",
                     "coordinates": [
                         [102.0, 0.0], [103.0, 1.0], [104.0, 0.0], [105.0, 1.0]
                     ]
                 },
                 "properties": {
                     "prop0": "value0",
                     "prop1": 0.0
                 }
               },
               { "type": "Feature",
                 "geometry": {
                     "type": "Polygon",
                     "coordinates": [
                         [ [100.0, 0.0], [101.0, 0.0], [101.0, 1.0],
                           [100.0, 1.0], [100.0, 0.0] ]
                     ]
                 },
                 "properties": {
                     "prop0": "value0",
                     "prop1": {"this": "that"}
                 }
              }
          ]
      };
   var geoArr = maptalks.GeoJSON.toGeometry(collection);
   ```

## maptalks Geometry to GeoJSON

All the maptalks geometry types have two methods to export its GeoJSON structure.

```javascript
geometry.toGeoJSON(options)
```
Exports a GeoJSON feature of the maptalks geometry.

* **options**: an export options
  * **geometry**: optional, default is true, whether export geometry.
  * **properties**: optional, default is true, whether export properties.

e.g.

```javascript
var marker = new maptalks.Marker([0, 100], { properties: { "prop0": "value0" }});
var feature = marker.toGeoJSON();
//{ "type": "Feature",
//   "geometry": {"type": "Point", "coordinates": [0, 100]},
//   "properties": {"prop0": "value0"}
//}
```
***
```javascript
geometry.toGeoJSONGeometry()
```
Only exports a GeoJSON geometry of maptalks the geometry.

e.g.

```javascript
var marker = new maptalks.Marker([0, 100], { properties: { "prop0": "value0" }});
var geometry = marker.toGeoJSONGeometry();
//{ "type": "Point", "coordinates": [0, 100] }
```

## Load GeoJSON with VectorLayer

VectorLayer can load GeoJSON data directly.
```javascript
var geojson = [{"type": "Point", "coordinates": [0, 100]}];
var vectorLayer = new maptalks.VectorLayer('v', geojson);
```

```javascript
var geojson = [{"type": "Point", "coordinates": [0, 100]}];
var vectorLayer = new maptalks.VectorLayer('v').addGeometry(geojson);
```

## Useful Utilities

### Load GeoJSON

A quick way to load a GeoJSON data file:

```javascript
maptalks.Ajax.getJSON(
   'http://host/geo.json',
    function (err, data) {
        if (err) {
           throw new Error(err);
        }
        vectorLayer.addGeometry(data);
    }
);
```

### Coordinates Conversion

Convert maptalks coordinates to GeoJSON style coordinates

```javascript
var coordinates = [
    new maptalks.Coordinate(0, 1), 
    new maptalks.Coordinate(0, 2), 
    new maptalks.Coordinate(0, 3)
];
var coordArr = maptalks.GeoJSON.toNumberArrays(coordinates);
//[[0,1], [0,2], [0,3]]

```

