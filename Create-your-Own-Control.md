It is very easy to create a new Control class. Only thing you need to do is extend ``maptalks.Control`` and add some interface methods:
* ``buildOn``: required, to create Control's HTML DOM Element.
* ``onRemove``: optional, a callback method when the control is removed from map, can be used to do some cleanup.

An example:

```javascript
      var MyControl = maptalks.Control.extend({

        options :{
          'position' : 'top-right',
          'content'  : 'My Control'
        },

        buildOn: function (map) {
          var dom = document.createElement('div');
          dom.style.className = 'my-control';
          dom.innerText = this.options['content'];
          return dom;
        },
        
        onRemove: function () {
           //cleanup when removed from map.
        }
      });

      var myControl = new MyControl().addTo(map);
```