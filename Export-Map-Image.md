Maptalks's map can be exported as a png/jpeg image, using Map's toDataURL method.

```javascript
var image = map.toDataURL(options);
```

* **options**, optional, an export options
  * **mimeType**: optional, mimeType of the export image, e.g.:'image/png', 'image/jpeg', 'image/webp'
  * **save**: optional, true | false, whether to save the image as a file.
  * **filename**: optional, the filename to save when options.save is true

``toDataURL`` is implemented based on HTML5 Canvas's toDataURL methods, so that only **layers with a canvas renderer** can be exported.

The parts **unable to export**:
* Layers rendered by dom (except for baseLayer)
* Map Controls
* Map UI Components (Menu, InfoWindow, UIMarker, etc)