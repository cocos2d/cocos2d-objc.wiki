## v2.1 new features ##

* Includes cocos2d and Chipmunk JavaScript bindings. Compatible with Chipmunk-JS and cocos2d-html5.
* Better integration with physics engines with `CCPhysicsSprite` and `CCPhysicsDebugNode`
* Better way to draw primitives by using `CCDrawNode`
* Improved `CCFileUtils`
* New `CCClippingNode`
* Gestures support for OS X
* Autorendering support in `CCRenderTexture`
* `CCScheduler` can also schedule blocks 
* Better OpenGL ES 2.0 code
* Supports PVR v3 file format
* 

## Features in detail ##

### `CCFileUtils` ###

Since v2.1-beta4, cocos2d can also search files in folders, based on the current device.
Be default cocos2d it still uses suffixes.

To enable the "search in folders" functionality, you have to do this:

```obj-c
CCFileUtils *sharedFileUtils = [CCFileUtils sharedFileUtils];

// Search in directories
[sharedFileUtils setSearchMode:kCCFileUtilsSearchDirectory];

// or search with suffixes (default mode)
[sharedFileUtils setSearchMode:kCCFileUtilsSearchSuffix];
```

If you are going to use folders, then you will have to create the following folders:

* `resources-iphone5hd` (for iphone 5 or newer with retina display enabled )
* `resources-iphone5` (for iphone 5 or newer with retina display disabled )
* `resources-iphonehd` (for retina display iphones )
* `resources-iphone`  (for non retina-display iphones )
* `resources-ipadhd` (for iPad with retina display enabled )
* `resources-ipad` (for iPad with retina display enabled )


### `CCMenuItem` ###

TODO

### OpenGL ES 2.0 ###

TODO