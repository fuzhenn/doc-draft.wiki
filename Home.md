![image](https://github.com/MapTalks/raster-collection/raw/master/screenshots/carto-dark.png)

[Maptalks](https://maptalks.org) is an open-source javascript library to create integrated 2D/3D maps. 

Maptalks brings data to maps by web standards, with Canvas, WebGL and other techniques like SVG/CSS3/HTML, and with full capabilities of modern browsers.

It's easy to extend. You can add new features as a plugin like adding new methods, creating new layers or interactions, etc.

This wiki focuses on advanced topics like guides of plugin development. For study of maptalks, you can refer to resources listed below.

## Resources

* [Examples](https://maptalks.github.io/examples/en/map/load/)
* [API Reference](https://maptalks.github.io/maptalks.js/api/0.x/Map.html)
* [Plugins](https://maptalks.org/plugins.html)

## Install

Maptalks.js can be installed in 2 ways:

* Standalone file

download the [lastest release](https://github.com/maptalks/maptalks.js/releases) and load it in your HTML page like:
```html
<link href="path/to/maptalks.css" rel="stylesheet" type="text/css" />
<script src="path/to/maptalks.min.js" type="text/javascript"></script>
```

* NPM
 
To install via NPM, you need to install [Node](http://www.nodejs.org) and then in shell:

```shell
npm install maptalks --save
```

## Supported Environments

Maptalks supports the following browsers
* Modern browsers: Chrome, Firefox, Edge, Safari
* IE9+ (only IE11 for 3D features)
* Mobile browsers: android, iOS

### Browsers

In browsers, maptalks registers itself as a global namespace `maptalks`. 

```HTML
<script src="path/to/maptalks.js"></script>
<script src="path/to/maptalks.heatmap.js"></script>
<script>
var map = new maptalks.Map('map', {
  center :[0, 0],
  zoom : 1 
});

//heatmap plugin extends maptalks with a new class HeatLayer
var heatmapLayer = new maptalks.HeatLayer('h', data)
.addTo(map);
</script>
```
### Node

On node, you can use any canvas-compatible container to initialize maps, e.g. [node-canvas](https://github.com/Automattic/node-canvas).

```javascript
const maptalks = require('maptalks');
const { createCanvas, loadImage } = require('canvas');
const canvas = createCanvas(200, 200);

const map = new maptalks.Map(canvas, {
  center : [0, 0],
  zoom : 1
});
```

### ES Modules

If your enviroment supports ES Modules, you can import maptalks's default bundle as a namespace.

```javascript
import * as maptalks from 'maptalks';
//plugin's classes should be imported directly like
import { ThreeLayer } from 'maptalks.three';

const map = new Map(canvas, {
  center : [0, 0],
  zoom : 1
});

const layer = new ThreeLayer('three');
```