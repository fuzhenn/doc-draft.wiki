Differenece between maptalks.Control and maptalks.UIComponent:
* Control is placed by pixel position, but an UI Component is placed by geographic coordinate
* UI Component can be set to be singleton globally if its options.single is true

Same with controls, to create an UI Component, the only thing you need to do is to extend maptalks.UIComponent and add some interface methods:

* ``buildOn``: required, to create UI Component's HTML DOM Element.
* ``getOffset``: optional, returns the dom element's position offset, useful when offset is dynamic.
* ``getEvents``: optional, provide an event map to register event listeners.
* ``onDomRemove``: optional, a callback when UI's dom is removed.
* ``onRemove``: optional, a callback when UI Component is removed from map.  

An example:

```javascript
var MyUI = maptalks.ui.UIComponent.extend({

  options :{
    'content'  : ''
  },

  buildOn: function (map) {
    var dom = document.createElement('div');
    dom.className = 'my-ui';
    dom.innerText = this.options['content'];
    return dom;
  },

  getOffset: function () {
    var size = this.getSize();
    //move anchor to center of UI
    return new maptalks.Point(-size.width / 2, -size.height / 2);
  },

  getEvents: function () {
    return {
      'zoomend' : this._flash
    };
  },

  onRemove: function () {
    if (this._flashTimeout) {
      clearTimeout(this._flashTimeout);
    }
  },

  _flash: function () {
    //flash after zoom.
    this.hide();
    var me = this;
    this._flashTimeout = setTimeout(function () {
      me.show();
    }, 200);
  }
});

//..Create a map instance

var ui = new MyUI({
  'content'   : 'My customized UI.'
});
ui.addTo(map).show(map.getCenter());
```