Maptalks is able to serialize geometries/layers/maps to JSON and vice versa.

What in maptalks can be serialized:

* Map
* Layer
* Geometry

## Contents
* [Geometry](#geometry)
  * [Serialize](#serialize)
  * [Deseralize](#deserialize)
* [Layer](#layer)
  * [Serialize](#serialize-1)
  * [Deseralize](#deserialize-1)
* [Map](#map)
  * [Serialize](#serialize-2)
  * [Deseralize](#deserialize-2)

## Geometry

### Serialize

```javascript
geometry.toJSON(options);
```
* **options**: optional, an export options
  * **geometry**: optional, default is true, whether exports geometry.
  * **properties**: optional, default is true, whether exports properties.
  * **options**: optional, default is true, whether exports instance options.
  * **symbol**: optional, default is true, whether exports symbol.
  * **infoWindow**: optional, default is true, whether exports infoWindow.

Parts of geometry unable to export are:
* **Menu**: because menu's functions can not be exported.
* **Event Listeners**: functions can not be exported.

An example JSON of a marker:

```json
{
    "feature": {
          "type": "Feature",
          "id" : "point1",
          "geometry": {"type": "Point", "coordinates": [0, 10]},
          "properties": {"prop0": "value0"}
    },
    "options":{
        "draggable" : true
    },
    "symbol":{
        "markerFile"  : "http://foo.com/icon.png",
        "markerWidth" : 20,
        "markerHeight": 20
    },
    "infowindow" : {
        "options" : {
            "style" : "black"
        },
        "title" : "this is a infowindow title",
        "content" : "this is a infowindow content"
    }
}
```

### Deserialize

```javascript
var geometry = maptalks.fromJSON(json);
```

* **json**: a JSON of geometry

## Layer

### Serialize
```javascript
layer.toJSON(options)
```

* **options**: optional, an export options

Each layer type has its own export options, you can refer the [API](https://maptalks.github.io/docs/api) documents for details.

The JSON are different from layer type to layer type, an example of a maptalks.TileLayer's profile JSON:

```json
{
    "type": "TileLayer",
    "id": "tile",
    "options": {
        "urlTemplate": "http://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
        "subdomains": ["a", "b", "c"],
        "tileSystem": "web-mercator"
    }
}
```

### Deserialize

```javascript
var layer = maptalks.Layer.fromJSON(json);
```

* **json**: a JSON of a layer

## Map

### Serialize

```javascript
map.toJSON(options)
```

* **options**: optional, an export options
  * **baseLayer**: optional, default is true, whether to export base layer's JSON, if yes, it will be used as layer's toJSON options.
  * **clipExtent**: optional, default is null, 	if set with an extent instance, only the geometries intersects with the extent will be exported. If set to true, map's current extent will be used.
  * **layers**: optional, default is null, whether to export layers' JSON, if yes, it will be used as layer's toJSON options. It can also be an array of layer export options with an "id" attribute to filter the layers to export.

An example:

```javascript
//Exports map's baseLayer and a vectorLayer with id of 'v'
var json = map.toJSON({
    'baseLayer' : true, 
    'layers' : [
        {
            'id':'v', 
            //ignore symbol and infoWindow of geometries
            'options':{'geometries':{'symbol':false, 'infoWindow':false}}
        }
    ]
});
```

An example of a map's JSON:

```JSON
{
    "version": "1.0",
    "extent": { 
        "xmin": 121.44757755523682, 
        "ymin": 31.201785508341086, 
        "xmax": 121.57838352447509, 
        "ymax": 31.280893884783325 
    },
    "options": { 
        "minZoom": 0, 
        "center": { "x": 121.51298053985595, "y": 31.241347978665402 }, 
        "zoom": 13 
    },
    "baseLayer": {
        "type": "TileLayer",
        "id": "tile",
        "options": {
            "urlTemplate": "http://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
            "subdomains": ["a", "b", "c"],
            "tileSystem": "web-mercator"
        }
    },
    "layers": [{
        "type": "VectorLayer",
        "id": "v",
        "options": {},
        "geometries": [{
            "feature": {
                "type": "Feature",
                "id": "point1",
                "geometry": { "type": "Point", "coordinates": [0, 10] },
                "properties": { "prop0": "value0" }
            },
            "options": {
                "draggable": true
            }
        }]
    }]
}
```

### Deserialize

```javascript
var map = maptalks.Map.fromJSON(container, json, options);
```

* **container**: HTML Element or id of the map container
* **json**: map JSON
* **options**: optional, an options
  * **baseLayer**: optional, default is true, whether to import baseLayer.
  * **layers**: optional, default is true, whether to import layers.