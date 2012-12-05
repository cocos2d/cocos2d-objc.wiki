# cocos2d-iphone and JavaScript

## Introduction ##

Since v2.1, [cocos2d-iphone](http://www.cocos2d-iphone.org) comes with JavaScript (JS) as a scripting language, meaning __you can create your whole game in JS__:

  * You can create `CCSprite`, `CCLayer`, `CCMenu`, `CCParticleSystem`, etc... in JS
  * You can even receive callbacks from cocos2d-iphone or chipmunk like `onEnter`, `onExit`, scheduled selectors, collision callbacks, in JS
  * You can create the game logic in JS
  * You can play music and sound effects in JS
  * You can create Physics games in JS
  * etc...

## Vision

Currently cocos2d is: _A fast, easy to use, free, and community supported 2D game engine_.  
And we want to do is go redefine it as: _A fast, easy to use, free, **multi platform**, and community supported 2D game **framework**_.

By multi platform, we mean iOS and Android in the mobile space and Web Browsers:
  * Write once, run it on the supported platforms. The common language is _JavaScript_

By framework, we mean:
  * An integrated framework for building 2D games:
    * Game engine: _cocos2d_
    * Physics Engine: _Chipmunk_
    * World Editor: _CocosBuilder_

### How are we doing it ?

There 2 big platforms:
  * Mobile: Code runs on top of native engines with JavaScript bindings
    * game engine: [cocos2d-iphone](http://www.cocos2d-iphone.org/) or [cocos2d-x](http://www.cocos2d-x.org) 
    * physics engine: [Chipmunk](http://chipmunk-physics.net)
  * Web Browsers: Code runs on top of 100% JavaScript engines:
    * game engine: [cocos2d-html5](http://www.cocos2d-html5.org)
    * physics engine: [chipmunk JS](https://github.com/josephg/Chipmunk-js)

![cocos2d JS](https://lh3.googleusercontent.com/-Ie0uyYWfj3w/UE5ttD-EC7I/AAAAAAAApBw/Oi7cN8p2DNg/s800/cocos2d-js-bindings.png) ![Chipmunk JS](https://lh4.googleusercontent.com/-hgq15ef75QI/UE5ttVtImfI/AAAAAAAApB4/bBe0XYwkWF8/s800/chipmunk-js-bindings.png)

The cocos2d-html5 API and the cocos2d-iphone + JS API, are exactly the same API. If you use the cocos2d JS API, your code will run both on Web Browses and Mobile Devices without changing a single line of code.

As an example, the game [Moon Warriors](http://www.cocos2d-iphone.org/downloads/MoonWarriors/) runs on top of Mobile ( _cocos2d-iphone + JS_ ), and on top of Web Browsers ( _cocos2d-html5_ ) without modifying a single line of code.

For information about how the JS Bindings are generated, go here: [JS Bindings homepage](https://github.com/zynga/jsbindings#readme)

### Status

|                   | Mobile                         | Web
--------------------|--------------------------------|--------------------
cocos2d             | iOS: 100%, Android: 100%       | 100%
CocosBuilder Reader | iOS: 100% / Android: 100%      | 100%
Chipmunk            | 95% (*)                        | 95% (**)

(\*): Not all the "C" Chipmunk library was bound.
(\*\*): [Chipmunk-JS](https://github.com/josephg/Chipmunk-js) seems to work pretty well, but we have not done comprehensive test yet.  

## How to install it ? ##

This information is only valid for cocos2d-iphone + JS bindings. For information about cocos2d-x + JS bindings, or cocos2d-html5, or Chipmunk-JS, please go to its home pages.

  1. Download cocos2d-iphone v2.1 from github:
    - [Download from github](https://github.com/cocos2d/cocos2d-iphone/tree/develop-v2#download-from-github) ( **recommended** )
    - [Or from a .tar.gz](http://www.cocos2d-iphone.org/download)

  2. Install the templates

		$ cd cocos2d-iphone
		$ ./install-templates.sh -f

  3. Open Xcode and do Xcode -> File -> New -> Project -> (select the cocos2d v2.x JavaScript template)

![cocos2d templates](https://lh6.googleusercontent.com/-a766gPxvUMk/UE-Aks6seMI/AAAAAAAApDI/79oBRkg6Ajk/s800/cocos2d_template.png)

The JavaScript template will create a project that has:
  * cocos2d-iphone + JS bindings
  * Chipmunk + JS bindings
  * CocosBuilder Reader + JS bindings
  * And a simple example in JavaScript in the `main.js` file


***

## Why JavaScript ?

The benefits of a scripting language are:

  * Faster development time
  * Great for prototyping purposes
  * Easier to learn than compiled languages
  * Portability

The benefits of JavaScript are:

  * Familiar language
  * You can port you mobile games to the Web... for free!

## JS Bound APIs

These are the projects that have JS bindings:

  * cocos2d-iphone
  * [Chipmunk](http://www.chipmunk-physics.net)
  * [CocosBuilder](http://www.cocosbuilder.com) Reader

That means that you can create a game cocos2d + chipmunk game using also CocosBuilder as the world editor.
cocos2d-iphone comes with a sample game called [Watermelon With Me](https://github.com/cocos2d/cocos2d-iphone/tree/develop-v2/tests/WatermelonWithMe) that uses cocos2d, Chipmunk Physics and Cocos
Builder.

## Performance of JavaScript

cocos2d-iphone uses [SpiderMonkey](https://developer.mozilla.org/en-US/docs/SpiderMonkey), the Firefox JS virtual machine (VM), to execute JS code.

The JS VM is extended to support all the cocos2d-iphone, Chipmunk and CocosBuilder Reader APIs. So, when you create a `CCSprite` in JS, you are actually creating an Objective-C `CCSprite`. When you create an action in JS, you are actually creating an Objective-C action, when you create a particle system in JS, you are actually creating an Objective-C particle system... and so on.

This approach is about 10x ~ 20x faster than HTML5 games even when they use accelerators like [directCanvas](http://dev.appmobi.com/index.php?q=content/directcanvas-accelerates-html5-game-performance)

Basically all the cocos2d-iphone, Chipmunk or CocosBuilder Reader APIs are going to perform almost at native speed. But you should pay attention to the following scenarios:
 
  * The performance could be slow down while the garbage collector is run. Workaround: Do not create many JS objects. Reuse as many as possible
  * Having a complex main loop could slow down the performance. Workaround: Profile your JS code, and if you can't further optimize it, write the expensive parts in Objective-C and create JS bindings for those functions.

## FAQ

### Does the JS code run on a `UIWebView` ?

No. 
It does not require a `UIWebView` to run. It uses SpiderMonkey (the Firefox JS virtual machine) to execute all the JS code. It does not use Apple's JS VM (JavaScriptCore).

### But does it render the graphics on a canvas element ?

No.
It uses JavaScript only as a scripting language, and not as a "web" context.
For rendering it uses the same rendering techniques as cocos2d-iphone: OpenGL ES for iOS and OpenGL for OS X.

JavaScript is used as a scripting language. It could have been Python, Lua or Ruby... but it is JavaScript. JavaScript is being used as a simple scripting language. No "web" components are being used.

### Can I run my game on the web ?

__YES!__

You can run it on a Web browser without modifying your JS source code.

What you have to do is to switch the game engine. Instead of using cocos2d-iphone + JS, you have to use 
[cocos2d-html5](http://www.cocos2d-html5.org). Your game will run on the web WITHOUT changing a single line of code!

As an example, the game [Moon Warriors](http://www.cocos2d-iphone.org/downloads/MoonWarriors/) runs on top of Mobile (_cocos2d-iphone + JS_), and on top of Web Browsers (_cocos2d-html5_) without modifying a single line of code.

### Can I run my physics game on the Web too ?

cocos2d-iphone + JS also supports Chipmunk. So, you can create a physics game in JS too by using Chipmunk.
Currently the Chipmunk + JS API does not match the [Chipmunk-JS](https://github.com/josephg/Chipmunk-js) API.
We are working having the same JS API for Chipmunk. Once we have that, your Chipmunk game will be able to run on top of cocos2d-iphone and in a web browser without changing your code.

### And what about Box2d support ?

cocos2d-iphone comes with Box2d since v0.8, and will continue to do so. So you can still use cocos2d-iphone + Box2d in your games with v2.1.
What v2.1 doesn't have is JavaScript bindings for Box2d. If you create JS bindings for Box2d, which has the exactly same API as the [Box2d-JS](http://box2d-js.sourceforge.net/) project, I will happily integrate it to the main branch.

### What about CocosBuilder ?

JavaScript bindings for CocosBuilder Reader (the loader) are already part of cocos2d-iphone.  
We are working on adding also JavaScript support for CocosBuilder (the editor), so you will be able to test, run, modify your game within CocosBuilder (the editor).


### Why would I run the game on top of cocos2d-iphone if it can run on top of cocos2d-html5 ?
For performance reasons.
cocos2d-iphone + JS runs like 20 times (not 20%) faster than cocos2d-html5 or any other HTML5 game engine.

Basically for mobile games you should use cocos2d-iphone + JS. And only use cocos2d-html5 for browser games.

### Can I download JS code from the web an execute it on my game ?

Although it technically possible to do that, Apple does not allow you to do that.
So, it is useful to do it when you are developing your game, but don't it for production.

### How can I generate JavaScript bindings for my project ?

The JavaScript Bindings documentation can be found here:
  * [JavaScript Bindings](https://github.com/zynga/jsbindings#readme) project.

### How does the JS code look like ?

Code copied from [Watermelon With Me](https://github.com/cocos2d/cocos2d-iphone/blob/develop-v2/tests/WatermelonWithMe/watermelon_with_me.js):

```js
// Load node from CocosBuilder
var node = cc.Reader.load("MainMenu.ccbi", this, winSize);
this.addChild( node );

// Obtain title from scene created with CocosBuilder
var label = node.getChildByTag( TITLE_TAG );
var o = label.getChildByTag( 8 );

// Run action on Sprite
var a_delay = cc.DelayTime.create(6);
var a_tint = cc.TintTo.create( 0.5, 0, 255, 0 );
var a_rotate = cc.RotateBy.create( 4, 360 );
var a_rep = cc.Repeat.create( a_rotate, 1000 );
var a_seq = cc.Sequence.create( a_delay, a_tint, a_delay.copy(), a_rep );
o.runAction( a_seq );
```

### Does it work on Mac ?

Yes.  
It works on OS X as well. Templates for cocos2d OSX + JavaScript are part of cocos2d-iphone v2.1


### Can I run it on Android ?
__YES!__

If your game is 100% in JS, then you can run it on Android by using [cocos2d-x + JS](http://www.cocos2d-x.org) instead of cocos2d-iphone + JS.

Another alternative is to use [Apportable](http://apportable.com/). They have successfully ported _Watermelon With Me_ to Android (and in 1 day) with its porting tool.


### What about Windows Phone 8 ?

The cocos2d-x team is adding Windows Phone 8 support. Once the port is working, you will be able to run your cocos2d-x + JS game on it.