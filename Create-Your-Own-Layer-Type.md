Layers stand in the middle of the stage of maptalks. A TileLayer draws tiles, a VectorLayer draws geometries, and you can create your own layer to visualize data, do interactions, etc.

To create a layer, you need 2 steps:

1. extend maptalks.Layer and add some interface methods:

   * **onAdd**:  optional, a callback method when the layer is added to a map. In **onAdd**, you can stop the rendering by returning false when you need to do some works before rendering like query a service / loading some resources, etc.
   * **onRemove** : optional, a callback when the layer is removed from map.
   * **toJSON** : required, a method to serialize the layer to a profile JSON object.
   * **fromJSON** : required and **static**, a static method to deserialize a profile JSON to the layer's instance.

2. create one or more renderers for the layer.

A renderer is a class taking over layer's display, interactions and listening to map's events. You can use any techs to implement a renderer for a layer like Canvas 2d, WebGL, SVG, or HTML + CSS. A layer can have more than one renderers: e.g. a TileLayer can be renderered by either "dom" or "canvas" which is decided by layer's **options.renderer**.

The default renderer for maptalks's Layer is **"canvas"**. The reason is Canvas 2d is easy, fast and enabling maps with many capabilities such as pixel manipulation, image exporting, server-side rendering that other techs like SVG, HTML don't have.

We provide a [CanvasRenderer](https://maptalks.github.io/docs/api/renderer.CanvasRenderer.html) which contains utility methods for canvas renderering. You can extend it to create a "canvas" renderer easily.

Here is an example layer which draws "hello world" in the center of the map, you can view it in the [link](#):

```javascript
const options = {
  'color' : 'Red'
};

class HelloLayer extends maptalks.Layer {

  constructor(id, content, options) {
    super(id, options);    
    this.content = content;    
  }

  getContent() {
    return this.content;
  }

  setContent(content) {
    this.content = content;
    return this;
  }
  
  onAdd() {
    console.log('A HelloLayer is added to map');
  }
  
  onLoad() {
    console.log('HelloLayer is about to load');
    // return true to let layer continue to load
    return true;
  }

  onRemove() {
    delete this.content;
    delete this.rgb;
    delete this.crs;
  }

  // serialize HelloLayer to a profile json
  toJSON() {
    return {
      'type'    : 'HelloLayer',
      'id'      : this.getId(),
      'options' : this.config(),
      'content' : this.getContent()
    };
  }

  // deserialize the profile json to a MyLayer instance.
  static fromJSON(json) {
    if (!json) {
        return null;
    }
    return new HelloLayer(json.id, json.content, json.options);
  }
}

// define default options
HelloLayer.mergeOptions(options);

// Register Layer's JSON Type
HelloLayer.registerJSONType('HelloLayer');

```



```javascript
//HelloLayer's renderer
class HelloLayerRenderer extends maptalks.renderer.CanvasRenderer {
  //constructor
  constructor(layer) {
      super(layer);
  }

  /**
  * an optional abstract method to implement
  * Check if has any external resources to load
  * If yes, load the resources before calling draw method
  * @returns {Array[]} an array of resource arrays [ [url1, width, height], [url2, width, height], [url3, width, height] .. ]
  */
  checkResources() {
    return [];
  }

  /**
  * a required abstract method to implement
  * draw the layer when map is not interacting (moving/zooming/dragrotating)
  * @abstract
  * @required
  */
  draw() {
    const map = this.getMap(),
    size = map.getSize();
    //prepare layer's canvas
    this.prepareCanvas();
    //convert center coordinate to containerPoint
    //a containerPoint is screen position from top-left of container.
    const point = map.coordinateToContainerPoint(map.getCenter());
    const text = this.layer.getText();
    //this.context is the CanvasRenderingContext2D of the layer canvas
    this.context.fillStyle = this.layer.options['textColor'];
    this.context.font = 'bold 50px sans-serif';
    const len = this.context.measureText(text);
    this.context.fillText(text, point.x - len.width / 2, point.y);
    //ask map to render
    this.completeRender();
  }
  
  /**
  * an optional abstract method to implement
  * draw the layer when map is interacting (moving/zooming/dragrotating)
  * you can balance performance and experience for higher fps of interacting.
  * May be skipped if fps is low, then a callback onSkipDrawOnInteracting will be called
  * @abstract
  * @optional
  * @param {Object} eventParam event parameters
  */
  drawOnInteracting(eventParam) {
    this.draw();
  }

  /**  
  * whether the layer is animating
  * If yes, draw or drawOnInteracting will be called in every frame
  * @optional
  */
  isAnimating() {
    return false;
  }
 
  /**
  * an optional parent method (not abstract) to override
  * tells whether the layer needs to redraw (draw or drawOnInteracting)  
  * @optional
  */
  needToRedraw() {
    if (map.isInteracting()) {
      return true;
    }
    return super.needToRedraw();
  }

  /**
  * A callback when layer is added to map and rendered for the first time
  * @optional
  */
  onAdd() {
    console.log('I am added');
  }

  /**
  * A callback when layer is removed from map
  * @optional
  */
  onRemove() {
    console.log('I am removed');
  }

  // event callbacks, choose to implement if you need
  onZoomStart(e) { super.onZoomStart(e); }
  onZoomEnd(e) { super.onZoomEnd(e); }
  onResize(e) { super.onResize(e); }
  onMoveStart(e) { super.onMoveStart(e); }
  onMoveEnd(e) { super.onMoveEnd(e); }
  onDragRotateStart(e) { super.onDragRotateStart(e); }
  onDragRotateEnd(e) { super.onDragRotateEnd(e); }
  onSpatialReferenceChange(e) { super.onSpatialReferenceChange(e); }
}

//register the renderer as a "canvas" renderer, the default renderer of all layers.
HelloLayer.registerRenderer('canvas', HelloLayerRenderer);
```
