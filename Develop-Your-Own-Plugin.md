It is encouraged to extend maptalks whenever you need for a better design and reuse in the future.

Maptalks's OOP system derives from [Leaflet](http://www.leafletjs.com)'s decent [OOP facilities](https://github.com/Leaflet/Leaflet/blob/master/src/core/Class.js) which is rather easy to use.

If you are not familiar with object oriented javascript, you can read this article to have a basic overview before you start.

* Introduction to Object-Oriented JavaScript [en](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Introduction_to_Object-Oriented_JavaScript)  [cn](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Introduction_to_Object-Oriented_JavaScript)

> This document contains content from [Leaflet docs](http://leafletjs.com/reference.html) which is licensed with [MIT](https://github.com/Leaflet/Leaflet/blob/gh-pages/LICENSE).

# Contents
* [Plugin?](#plugin)
* [Add New Methods or Fields to Classes](#add-new-methods-to-fields-on-classes)
* [Class System](#class)
  * [Create a Class](#create-a-class)
  * [Inheritance](#inheritance)
  * [Options](#options)
  * [Includes](#includes)
  * [Statics](#statics)
  * [Constructor Hooks](#constructor-hooks)

# Plugin?

YES!

You can write a plugin to:

* Add new methods or fields to the existing classes.

  > e.g. [a plugin](https://github.com/fuzhenn/maptalks.isects.js/blob/master/maptalks.isects.js) to define a ``isects`` method on maptalks.Polygon to detect if it is [self-intersection](https://en.wikipedia.org/wiki/List_of_self-intersecting_polygons).
* Extend a class to do anything you want.

  > e.g. create a [maptalks.HeatLayer](https://github.com/fuzhenn/maptalks.heatlayer.js) as a subclass of maptalks.Layer to draw heatmaps on a map.

* Create new map controls or UI components
* Create useful tools 

  > e.g. [a player plugin](https://github.com/MapTalks/maptalks.routeplayer.js) for GPS routes playback.
* Build from the ground up for something big.

  > e.g. [a client plugin](https://github.com/MapTalks/maptalks.mapresty.js) of [mapresty](https://github.com/MapTalks/mapresty) for maptalks.

# Add New Methods or Fields to Classes

Whenever you want to add new methods or fields on an existing class, you can simply add them on the class's prototype which is shared by all the instances.

```javascript
maptalks.Map.prototype.greet = 'Hello!';
maptalks.Map.prototype.sayHello = function () {
    alert(this.greet);
}
//.. Create a map instance
// call sayHello method, alerting "Hello!"
map.sayHello();
```

Or use a facility method ``maptalks.Util.extend`` if you have many methods or fields to add.

```javascript
maptalks.Util.extend(maptalks.Map.prototype, {
    greet : 'Hello!',
    
    sayHello : function () {
        alert(this.greet);
    }
});

//.. Create a map instance
// call sayHello method, alerting "Hello!"
map.sayHello();
```

# Class

## Create a Class

``maptalks.Class`` is the root class of all the maptalks classes, you can simply inherit it to create a new class.

```javascript
var MyClass = maptalks.Class.extend({
    // class constructor
    initialize: function (greet) {
        this.greet= greet;
    },

    sayHello: function () {
        alert(this.greet);
    }
});

// create an instance of MyClass, passing "Hello" to the constructor
var a = new MyClass("Hello!");

// call sayHello method, alerting "Hello!"
a.sayHello();
```

The initialize method is ``MyClass``'s constructor function, meaning that it gets called when you do ``new MyClass(...)``.

In addition to implementing a simple classical inheritance model, it introduces several special properties for convenient code organization — **options**, **includes** and **statics**. 

## Inheritance

maptalks.Class.extend is used to create new classes, but it can be also used on any class to inherit from it:

```javascript
var MyChildClass = MyClass.extend({
    // ... new properties and methods
});
```

This will create a class that inherits all methods and properties of the parent class (through a proper prototype chain), adding or overriding the ones you pass to extend. It will also properly react to instanceof:

```javascript
var a = new MyChildClass();
a instanceof MyChildClass; // true
a instanceof MyClass; // true
```

You can call parent methods (including constructor) from corresponding child ones (as you do with super calls in other languages) by accessing parent class prototype and using JavaScript's call or apply:

```javascript
var MyChildClass = MyClass.extend({
    initialize: function () {
        MyClass.prototype.initialize.call(this, "Yo!");
    },

    sayHello: function () {
        MyClass.prototype.sayHello.call(this);
    }
});

var a = new MyChildClass();
a.sayHello(); // alerts "Yo!"
```

## Options

**options** is a special property that unlike other objects that you pass to extend will be merged with the parent one instead of overriding it completely, which makes managing configuration of objects and default values convenient:

```javascript
var MyClass = maptalks.Class.extend({
    options: {
        myOption1: 'foo',
        myOption2: 'bar'
    }
});

var MyChildClass = MyClass.extend({
    options: {
        myOption1: 'baz',
        myOption3: 5
    }
});

var a = new MyChildClass();
a.options.myOption1; // 'baz'
a.options.myOption2; // 'bar'
a.options.myOption3; // 5
```

There's also maptalks.Util.setOptions, a method for conveniently merging options passed to constructor with the defaults defined in the class:

```javascript
var MyClass = maptalks.Class.extend({
    options: {
        foo: 'bar',
        bla: 5
    },

    initialize: function (options) {
        maptalks.Util.setOptions(this, options);
        ...
    }
});

var a = new MyClass({bla: 10});
a.options; // {foo: 'bar', bla: 10}
```

**options** should be updated by ``config``, a method defined on ``maptalks.Class`` which will update options to the given value and update related properties or enable/disable handlers at the same tim. You can also define a callback method on classes named ``onConfig`` to do something when **options** is updated by ``config`` method:

```javascript
var MyClass = maptalks.Class.extend({
    options: {
        foo: 'bar',
        bla: 5
    },
    
    initialize: function (options) {
        maptalks.Util.setOptions(this, options);
        ...
    },

    //conf is a key-value object of changed options.
    onConfig: function (conf) {
       if (conf.bla != null) {
           alert('options.bla is set to ' + conf.bla);
       }
    }
});

var a = new MyClass({bla: 10});

a.config('bla', 0); // alert "options.bla is set to 0".

a.config({'bla' : 3}); // also accepts key-values.

a.config(); // returns a shallow copy of options: {foo: 'bar',bla: 3}
```

## Includes

includes is a special class property that merges all specified objects into the class (such objects are called mixins). 

```javascript
var MyMixin = {
    foo: function () { ... },
    bar: 5
};

var MyClass = maptalks.Class.extend({
    includes: MyMixin
});

var a = new MyClass();
a.foo();
```

You can also do such includes in runtime with the include method:

```javascript
MyClass.include(MyMixin);
```

## Statics

**statics** is just a convenience property that injects specified object properties as the static properties of the class, useful for defining constants:

```javascript
var MyClass = maptalks.Class.extend({
    statics: {
        FOO: 'bar',
        BLA: 5
    }
});

MyClass.FOO; // 'bar'
```

## Constructor Hooks

In order to develop a plugin, you often need to add additional initialization code to existing classes. You can do it easily using the addInitHook method:

```javascript
MyClass.addInitHook(function () {
    // ... do something in constructor additionally
    // e.g. add event listeners, set custom properties etc.
});
```

You can also use the following shortcut when you just need to make one additional method call:

```javascript
MyClass.addInitHook('methodNameOfMyClass', arg1, arg2, …);
```