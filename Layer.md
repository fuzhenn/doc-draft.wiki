# Introduction

Layer is the core of maptalks, map does nearly everything by layers: display base maps by TileLayer, load sptaial data by VectorLayer and draw heatmaps by [HeatMap](https://github.com/maptalks.heatmap), etc.

Each layer is an independent mechanism.

* Independent: No correlation with each other
* A mechanism: Every layer can have its own data format, rendering mechanism, interactions, spatial processing, etc.
* Inheritance: Child layer can extend parent layer, e.g: inherits parent's data format with a new rendering mechanism

You can use layers to draw simple points/lines/polygons, load 3D terrain data, or create complicated interactions or animations. They are all layers.

# maptalks's common layers

## TileLayer

[API](https://maptalks.github.io/maptalks.js/api/0.x/TileLayer.html) | [Examples](http://maptalks.github.io/examples/en/tilelayer-projection/canvas-renderer/#tilelayer-projection_canvas-renderer)

To display raster tiles, TileLayer uses different [[Tile System|tile-system]]([API](https://maptalks.github.io/docs/api/TileSystem.html)) to load tiles from different coordinate systems.

## VectorLayer

[API](https://maptalks.github.io/maptalks.js/api/0.x/VectorLayer.html) | [Examples](http://maptalks.github.io/examples/en/layer/vectorlayer-batch-add/#layer_vectorlayer-batch-add)

Load vector data including Marker, LineString, Polygon, MultiPoint, MultiLineString, MultiPolygon, GeometryCollection and extended geometries like Curve, Ellipse, Rectangle

## CanvasLayer

[API](https://maptalks.github.io/maptalks.js/api/0.x/CanvasLayer.html) | [Examples](http://maptalks.github.io/examples/en/layer/canvaslayer/#layer_canvaslayer)

CanvasLayer is a HTML5 Canvas based layer, provides methods(prepareToDraw, draw) to manipulate canvas operations. It also provides some methods helpful for animations.

## ParticleLayer

[API](https://maptalks.github.io/maptalks.js/api/0.x/ParticleLayer.html) | [Examples](http://maptalks.github.io/examples/en/layer/particlelayer/#layer_particlelayer)

A child layer of CanvasLayer, it encapsulate particle's paintinging, you can simply implement its `getParticles` method to draw various particles on map.

## CanvasTileLayer
[API](https://maptalks.github.io/maptalks.js/api/0.x/CanvasTileLayer.html) | [Examples](https://maptalks.github.io/docs/examples/en/index.html#otherlayer,canvastilelayer)

CanvasTileLayer is a child layer of TileLayer, each tile of CanvasTileLayer is an independent canvas container instead of image.

# Plugin Layers

## ClusterLayer

[Link](https://github.com/maptalks/maptalks.markercluster)

ClusterLayer, to cluster markers into customizable clusters, a child layer of VectorLayer.

## HeatLayer

[Link](https://github.com/maptalks/maptalks.heatmap)

HeatLayer, to draw data as heatmap.

## AnimateMarkerLayer

[Link](https://github.com/maptalks/maptalks.animatemarker)

AnimateMarkerLayer, to draw markers with customizable animations, a child layer of VectorLayer.

You can go to [plugins](https://maptalks.org/plugins.html#layers) to check out other useful layers.