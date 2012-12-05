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

If you are going to use folders, then you will have to create at least one of the following folders:

* `resources-iphone5hd` (for iPhone 5 retina resources )
* `resources-iphone5` (for iPhone 5 non-retina resources )
* `resources-iphonehd` (for iPhone retina resources )
* `resources-iphone`  (for iPhone non-retina resources )
* `resources-ipadhd` (for iPad retina resources )
* `resources-ipad` (for iPad non-retina resources )
* `resources-mac` (for OS X resources)
* `resources-machd` (for OS X retina resources. N/A yet)

The new API to search for iPhone resources if you are on an iPad is:
```objective-c
[fileutils setEnableiPhoneResourcesOniPad:YES];

// The old way to do it (deprecated, and will be removed in the near future) was:
[fileutils setEnableFallbackSuffixes:YES];
```

### `CCMenuItem` ###

TODO

### OpenGL ES 2.0 ###

TODO