# JavaScript (JS) Bindings Programming Guide #

This information is valid for the JS Bindings (JSB) project (JSB for cocos2d, Chipmunk and CocosBuilder Reader).
The information presented here might not be valid for [cocos2d-html5](http://www.cocos2d-html5.org) or [Chipmunk-JS](https://github.com/josephg/chipmunk-js) projects.


## Subclassing native objects in JS ##

Although JS does not have proper classes, they can be simulated with some code. There are many well-known ways to simulate classes in JS, and most probably all of them should work to subclass native object in JS, but at the moment, only 2 ways are supported:

  * Subclassing using Google Closure
  * Subclassing using .extend

 Subclassing native objects in JS is like subclassing a JS object in JS, with one addition: somewhere in the constructor or initialization method the native object should be linked to the JS object. Let's see how to do it in detail:

### Google closure ###
( Reference: [Google Closure](https://code.google.com/p/closure-library/))

A very small subset of Google Closure is already included in the JSB source code (file: [jsb_constants_cocos2d.js](https://github.com/zynga/jsbindings/blob/master/src/js/jsb_constants_cocos2d.js)) in order to support classes / subclassing.

How to use it:
```js
// Subclassing a native object in JS
var MyLayer = function() {

    //
    // VERY IMPORTANT
    //
    // Only subclasses of a native classes MUST call __associateObjectWithNative
    // Failure to do so, it will crash.
    //
    var parent = goog.base(this);
    __associateObjWithNative( this, parent );
    // It will call the "init" method on CCLayer
    this.init();

    this.title = function () {
        return "Hello";
    };
};
// JS link between the native object and the JS object
goog.inherits(MyLayer, cc.Layer );

// Prototypes:
MyLayer.prototype.onEnter = function () {
    // Do something, but do not call "super.onEnter()"
    // XXX DO NOT DO THIS: goog.base(this, 'onEnter');
};
```

And if you want to subclass a subclass of native object, then it even easier:
```js
// Subclassing a subclass of a native object
var MyLayer2 = function() {

    goog.base(this);

    this.title = function() {
        return 'Hola';
    };
};
goog.inherits( MyLayer2, MyLayer );

```


### class.extend ###

( Reference: [Simple JavaScript Inheritance](http://ejohn.org/blog/simple-javascript-inheritance/) )

Coming soon