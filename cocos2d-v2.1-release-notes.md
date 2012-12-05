## v2.1 new features ##

* Includes cocos2d and Chipmunk JavaScript bindings. Compatible with Chipmunk-JS and cocos2d-html5.
* Better integration with physics engines with `CCPhysicsSprite` and `CCPhysicsDebugNode`
* Better way to draw primitives by using `CCDrawNode`
* Improved `CCFileUtils`:
  * Support for iPhone 5 resources
  * Option to search on folders instead of using suffixes
* New `CCClippingNode`
* Gestures support for OS X
* Autorendering support in `CCRenderTexture`
* `CCScheduler` can also schedule blocks 
* Better OpenGL ES 2.0 code
* Supports PVR v3 file format
* 

## Features in detail ##

### `CCFileUtils` ###

__Feature add in v2.1-beta4__

`CCFileUtils` has the option to search resources in folders, instead of suffixes. By default cocos2d it still uses suffixes.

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

To search for iPhone resources if you are on an iPad is, you have to do:
```objective-c
// New API
[fileutils setEnableiPhoneResourcesOniPad:YES];

// The old way to do it (deprecated, and will be removed in the near future) was:
[fileutils setEnableFallbackSuffixes:YES];
```

#### iPhone5 suffix ####

The suffixes for iPhone 5 are:
* `-wide` : iPhone 5 non-retina display resources
* `-widehd` : iPhone 5 retina display resources

How
### `CCMenuItem` ###

TODO

### OpenGL ES 2.0 ###

TODO