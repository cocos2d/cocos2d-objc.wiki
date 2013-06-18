## Misc information ##
* API Reference: [v2.1 API Reference](http://www.cocos2d-iphone.org/api-ref/2.1.0/)
* Download: [cocos2d-iphone download](http://www.cocos2d-iphone.org/download)
* Full Changelog: [cocos2d-iphone Changelog](https://github.com/cocos2d/cocos2d-iphone/blob/release-2.1-rc2/CHANGELOG)

## v2.1 new features ##

* Includes cocos2d, Chipmunk and OpenGL JavaScript bindings. Compatible with [cocos2d-html5](http://cocos2d-html5.org), [Chipmunk-JS](https://github.com/josephg/Chipmunk-js) and [WebGL](http://www.khronos.org/webgl/)
* Better integration with physics engines with `CCPhysicsSprite` and `CCPhysicsDebugNode`
* Better way to draw primitives by using `CCDrawNode`
* Improved `CCFileUtils`:
  * Support for iPhone 5 resources
  * Option to search on folders instead of using suffixes
  * Added _lookup filenames_ dictionary. Useful for cross-platform development.
* New `CCClippingNode`
* Gestures support for OS X
* Autorendering support in `CCRenderTexture`
* `CCScheduler` can also schedule blocks 
* Better OpenGL ES 2.0 code
* Support of cascading `opacity` and `color`
* Supports PVR v3 file format, with auto premultiplied-alpha support
* Stackable `position` actions
* Objects uses the '_' prefix for ivars. It is no longer used as a suffix.
* `CCLabelTTF` supports stroke and shadow


## JavaScript Bindings ##

_Feature added in v2.1-beta1, and further improved in the remaining betas_

cocos2d-iphone comes with JavaScript (JS) as scripting language. This means that you can use JS in your game. You can develop all your game in JS, only part of it in JS, or just nothing.


### Mini FAQ ###

__Q__: Why did you choose JavaScript and not Lua, Python or XXX ?  
__A__: We chose it because it is easy to embed, fast, with a small footprint, and it gives us __portability to the Web__.

__Q__: What do you mean by __portability to the Web__ ?  
__A__: It means that you can run your code on any web browser. We ported the cocos2d JS API and the Chipmunk JS API to the Web ( [cocos2d-html5](http://www.cocos2d-html5.org) and [Chipmunk-JS](https://github.com/josephg/Chipmunk-js) ), and to Android as well with [cocos2d-x](http://www.cocos2d-x.org) . So if you develop your game using our JS API, you can run your game on Web and on Android without additional development costs. As a proof of it, here are 5 demos than run on iOS, Android and Web:
* [Crystal Craze](http://www.cocos2d-iphone.org/t/js-tests/games/CrystalCraze/Published-HTML5/)
* [Watermelon With Me](http://www.cocos2d-iphone.org/t/js-tests/games/WatermelonWithMe/)
* [CocosDragon](http://www.cocos2d-iphone.org/t/js-tests/games/CocosDragonJS/Published%20files%20HTML5/)
* [Moon Warriors](http://www.cocos2d-iphone.org/t/js-tests/games/MoonWarriors/)
* [cocos2d tests](http://www.cocos2d-iphone.org/t/js-tests/tests/)

__Q__: Where does the JS code run ? in a `UIWebView` ? Does it support CSS / HTML5 ?  
__A__: The JS code is executed in the JS virtual machine that is bundled with cocos2d: SpiderMonkey. No calls to `UIWebView` are generated. And CSS, HTML or any other browser specific feature are not supported. It is worth noting that JavaScript is a subset of the HTML standard. We only support JavaScript, not the whole HTML standard.

__Q__: Why did you choose [SpiderMonkey](https://developer.mozilla.org/en-US/docs/SpiderMonkey) as the JS virtual machine ?  
__A__: Actually we first started with JavaScriptCore, and we switched to SpiderMonkey for possible license issues. We are very happy users of SpiderMonkey. The API is easy to understand, works great on iOS and Android, new features are added every 6 weeks, and it is very stable.

__Q__: I want to learn more about the cocos2d and JS bindings. Do you have more info ?  
__A__: Yes, try these links:
* [Introduction to cocos2d and JS](https://github.com/cocos2d/cocos2d-iphone/wiki/cocos2d-and-JavaScript)
* [JS Bindings internals](https://github.com/zynga/jsbindings#readme)

__Q__: I am not interested in JS at all, can I remove it from cocos2d ?  
__A__: JS is an __optional__ feature. It will only be included in your game if you create your game from the _cocos2d with JavaScript_ template.


## `CCFileUtils` ##

_Features added in v2.1-beta4 and v2.1-rc0_

### Resources folders ###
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

### iPhone 5 support ###

The suffixes for iPhone 5 are:
* `-widehd`, iPhone 5 retina display resources (will be changed to `-iphone5hd` in the next beta)
* `-wide`, iPhone 5 non-retina display resources (will be changed to `-iphone5` in the next beta)

The folders for iPhone 5 are:
* `resources-iphone5hd`, for iPhone5 retina resources
* `resources-iphone5`, for iPhone5 non-retina resources

### Changing the suffixes or directories in runtime ###

If you want to change the default suffixes, or default folder names, you can do it in runtime with these new APIs:

```objective-c
// CCFileUtils 
@property (nonatomic, copy) NSMutableDictionary *directoriesDict;
@property (nonatomic, copy) NSMutableDictionary *suffixesDict;
```

Let's say that you want to change the suffixes for iPhone 5 for "-568h".
```objective-c
[[fileutils suffixesDict] setObject:@"-568h" forKey:kCCFileUtilsiPhone5HD];
```

Or that you want to use the ipad resource folder for your Mac game:
```objective-c
[[fileutils directoriesDict] setObject:@"resources-ipad" forKey:kCCFileUtilsMac];
```

### Search Paths ###

Another new feature of `CCFileUtils` is that you can specify new search paths for your assets. By default, the only search path is `""` (current directory), but you can specify additional paths. 
Let's say that you want to move some of your resources under the `"res"`, others in `"res/sounds"`, and others have it in the default folder. What you have to do is:
```objective-c
// Search first in "res", then in "res/sounds", and finally in ""
[fileutils setSearchPath: @[ @"res", @"res/sounds", kCCFileUtilsDefaultSearchPath ] ];
```

### Resolution independent resources ###

A new API was added to search for resolution-independent resources, such as sounds files.
```objective-c
-(NSString*) fullPathFromRelativePathIgnoringResolutions:(NSString*)relPath;
```

example:
```objective-c
NSString *fullpath = [fileutils fullPathFromRelativePathIgnoringResolutions:@"background_music.mp3"];
```

### filename Lookup dictionary ###

This feature was added with cross-platform support in mind. Useful if you are using JS bindings, or using any Obj-C cross-platform toolchain like [Stella SDK](http://www.yeecco.com/stella/features), [Apportable](http://www.apportable.com/), [Noodle Cake](http://www.noodlecake.com/publishing/) or [Djinnworks Game Engine](http://www.djinnworks.at/?page_id=348).

```objective-c
// How to use it:
[fileutils  loadFilenameLookupDictionaryFromFile:@"filenames.plist"];
```
And _filenames.plist_ is file that contains a dictionary of filenames.
Example of a valid .plist file: [lookup-mobile.plist](https://github.com/cocos2d/cocos2d-js-tests/blob/master/tests/FileUtils/lookup-mobile.plist)

It is useful it you create want to use different assets formats for the different platforms. 
For iOS you might want to use the .caf file format for sounds, but for Android you might want to use .ogg. 
Another common example is texture formats. On iOS you might want to use PVRTC, but on Android you might want to use ETC2. 
So, instead of adding `#ifdef` in your code, you can simple crete one of these dictionaries for each of the supported platforms.

## `CCClippingNode` ##

_Feature added in v2.1-beta3_

TODO

## `CCDirector` ##

_Feature added in v2.1-rc2_

Added `-(void) popToSceneStackLevel:(NSUInteger)level;`. It allows you to pop to a certain scene from the scene stack.

`-(void) popToRootScene;` will call `-(void) end;` if the current scene to the root one. Its implementation was changed. It simply calls `[self popToSceneStackLevel:1];`

## `CCDrawNode` ##

_Feature added in v2.1-beta_

`CCDrawNode` deprecates the drawing primitives like `ccDrawPoly`, `ccDrawPoint`, etc...
This new node lets you draw primitives (Points, Segments and Polygons), but the following features:
 - All the draw calls are batched (faster)
 - It is antialiased
 - No need to override the `draw` method (like in the old drawing primitives).

New APIs:
```objective-c
@interface CCDrawNode
/** draw a dot at a position, with a given radius and color */
-(void)drawDot:(CGPoint)pos radius:(CGFloat)radius color:(ccColor4F)color;

/** draw a segment with a radius and color */
-(void)drawSegmentFrom:(CGPoint)a to:(CGPoint)b radius:(CGFloat)radius color:(ccColor4F)color;

/** draw a polygon with a fill color and line color */
-(void)drawPolyWithVerts:(CGPoint*)verts count:(NSUInteger)count fillColor:(ccColor4F)fill borderWidth:(CGFloat)width  borderColor:(ccColor4F)line;

/** Clear the geometry in the node's buffer. */
-(void)clear;
@end
```

Example:
```objective-c
// create the Draw Node
CCDrawNode *draw = [[CCDrawNode alloc] init];

// Draw 10 circles
for( int i=0; i < 10; i++)
	[draw drawDot:ccp(winSize.width/2, winSize.height/2) radius:10*(10-i) color:ccc4f(CCRANDOM_0_1(), CCRANDOM_0_1(), CCRANDOM_0_1(), 1)];

// Draw polygon
CGPoint points[] = { {winSize.height/4,0}, {winSize.width,winSize.height/5}, {winSize.width/3*2,winSize.height} };
[draw drawPolyWithVerts:points count:sizeof(points)/sizeof(points[0]) fillColor:ccc4f(1,0,0,0.5) borderWidth:4 borderColor:ccc4f(0,0,1,1)];
```

### Bugs ###
Only convex filled polygons are supported in `drawPoly`. Support for concave polygons coming soon.

## `CCLabelTTF` ##
_Feature added in v2.1-final_

cocos2d supports stroke and shadow in `CCLabelTTF`. Also a new API was added to create labels: `CCLabelTTF labelWithString:(NSString*)label fontDefinition:(CCFontDefinition*)fontDefinition`

Example:
```objective-c
CCFontDefinition *tempDefinition = [[CCFontDefinition alloc]initWithFontName:@"Helvetica" fontSize:32];

tempDefinition.dimensions    = CGSizeMake(0,0);
tempDefinition.alignment     = kCCTextAlignmentRight;
tempDefinition.vertAlignment = kCCVerticalTextAlignmentTop;
tempDefinition.lineBreakMode = kCCLineBreakModeWordWrap;

// shadow
CGSize shadowOffset;
shadowOffset.width  = 7;
shadowOffset.height = 7;
[tempDefinition enableShadow:true];
[tempDefinition setShadowBlur: 1.0];
[tempDefinition setShadowOffset:shadowOffset];

// stroke
ccColor3B strokeColor;
strokeColor.r = 0;
strokeColor.g = 0;
strokeColor.b = 255;
[tempDefinition enableStroke:true];
[tempDefinition setStrokeColor:strokeColor];
[tempDefinition setStrokeSize:1];

// fill color
ccColor3B fillColor;
fillColor.r = 255;
fillColor.g = 0;
fillColor.b = 0;
tempDefinition.fontFillColor = fillColor;

CCLabelTTF *shadowLabel =[CCLabelTTF labelWithString:@"Test Shadow" fontDefinition:tempDefinition];
shadowLabel.position = ccp(s.width/2,s.height/2 );
[self addChild:shadowLabel];
```

## `CCMenuItem` ##

_Feature added in v2.1-beta4. In beta4 `releaseBlockAtCleanup` it was disabled disabled, but in rc0 it was enabled again._

cocos2d supports blocks in `CCMenuItem` objects. Since it is very easy create circular references, a feature (bug) was introduced in v2.0: the block will be released at `cleanup` time.

This "feature" helps users to prevent circular references. It also helps users to learn bad programming practices regarding blocks. So in v2.1, a new ivar was added to `CCMenuItem`: `releaseBlockAtCleanup`. On v2.1, this ivar has a default value of `YES`, but in v2.2 it will be changed to `NO`.

To summarize, in v2.0 and v2.1, if you have a circular reference in the `CCMenuItem` object, cocos2d will break the circular reference for you (no memory leaks). But in v2.2 (or v3.0), cocos2d no longer will do that, and a big memory leak might occur in your game. So, check your blocks!

Understanding circular references with blocks:
```objective-c
// WRONG WRONG WRONG
// Circular reference
@interface Sample
-(id) init
{
	if( (self=[super init]) ) {
		CCMenuItem *item = [CCMenuItemFont itemWithString:@"Press Me" block:^(id sender) {
			// "self" is being retained by the "block",
			// and the "block" is retained by the "item"
			[self doSomething];
		}
							];
		
		// "item" is being retained by the "mennu"
		CCMenu *menu = [CCMenu menuWithItems:item, nil];
		
		
		// and the "menu" is being retained by "self"
		[self addChild:menu];
	}
	return self;
}
@end
```

```objective-c
// OK OK OK
// No circular reference 
@interface Sample
-(id) init
{
	if( (self=[super init]) ) {
		// If you have an ARC enabled project, you should replace __block with __weak
		__block id copy_self = self;
		CCMenuItem *item = [CCMenuItemFont itemWithString:@"Press Me" block:^(id sender) {
			// the "block" is retained by the "item"
			// but "self" is NOT being retained, since it uses "copy_self" instead.
			[copy_self doSomething];
		}
							];
		
		// "item" is being retained by the "mennu"
		CCMenu *menu = [CCMenu menuWithItems:item, nil];
		
		
		// and the "menu" is being retained by "self"
		[self addChild:menu];
	}
	return self;
}
@end
```

## `CCRenderTexture` ##

TODO

## Stackable Actions ##

__BACKWARD INCOMPATIBLE FEATURE__

All the actions that modify the `position` property are stackable. That means that if you run a `CCMoveBy` action and a `CCJumpBy` action at the same time on the same node, the result will be the sum of both actions.
Stackable actions:
* `CCMoveBy`, `CCMoveTo`
* `CCJumpBy`, `CCJumpTo`
* `CCBezierBy`, `CCBezierTo`
* `CCCatmullRomBy`, `CCCatmullRomTo`
* `CCCardinalSplineBy`, `CCCardinalSplineBy`

```objective-c
// The following code will run 2 MoveBy actions on the same sprite.
// After 2 seconds, the sprite position will be (200,200).
// WARNING: In 2.0 the end position will be (0,200), and not (200,200)
id action1 = [CCMoveBy actionWithDuration:2 position:ccp(200,0)];
id action2 = [CCMoveBy actionWithDuration:2 position:ccp(0,200)];
[sprite runAction:action1];
[sprite runAction:action2];
```
To disable this feature, edit `ccConfig.h` file and do:
```C
// Should be 0 to disable it. Enabled by default
#define CC_ENABLE_STACKABLE_ACTIONS 0
```

## ivars using '_' as prefix ##

__BACKWARD INCOMPATIBLE FEATURE__

Apple used to [discourage developers the use `_` as prefix](http://developer.apple.com/library/mac/#documentation/Cocoa/Conceptual/CodingGuidelines/Articles/NamingBasics.html#//apple_ref/doc/uid/20001281) for the ivars to prevent conflicts with Apple's classes. Recently Apple reverted that, and now it is encouraging developers to use `_` as prefix for the ivars. In fact modern Xcode clang compilers auto-generate ivars with `_` as prefix.

So, all the ivars in cocos2d were renamed. Instead of using `_` as a suffix, `_` is being used as a prefix.

How to migrate your code to v2.1:
```objective-c
// My CCSprite subclass
-(void) something
{
   // old code
   color_ = ccWHITE;

   // new code should be:
   _color = ccWHITE;

   // or better yet:
   self.color = ccWHITE;
}
```

## Improved Physics Support ##

### `CCPhysicsSprite` ###

_Feature added in v2.1-beta1 and updated in v2.1-rc0_

The `PhysicsSprite` class that was created by the Box2d and Chipmunk templates was _promoted_ as a first citizen class inside cocos2d. Its new name is `CCPhysicsSprite`.

Basically it binds a physics body (either a Box2d body or Chipmunk body) with a cocos2d sprite, and the sprite is automatically updated according to the `body` properties.

How to use it:
```objective-c
// For Box2d
b2Body *body = world->CreateBody(&bodyDef);
CCPhysicsSprite *sprite = [CCPhysicsSprite spriteWithFile:@"grossini.png"];
sprite.b2Body = body;

// For Chipmunk
cpBody *body = cpBodyNew(1.0f, cpMomentForPoly(1.0f, num, verts, cpvzero));
CCPhysicsSprite *sprite = [CCPhysicsSprite spriteWithFile:@"grossini.png"];
sprite.cpBody = body;
```

If you plan to use it, you should define the following preprocessor macros:
 - For Box2d define: `CC_ENABLE_BOX2D_INTEGRATION`
 - For Chipmunk define: `CC_ENABLE_CHIPMUNK_INTEGRATION`

If you create a new Box2d or Chipmunk project from the templates, then those macros will be defined automatically by the templates.

### `CCPhysicsDebugNode` ###

_Feature added in v2.1-beta1_

`CCPhysicsDebugNode` is a subclass of `CCDrawNode` that draws all the physics objects from a physics "world".
It draws:
 - AABBs
 - Joints
 - Shapes

How to use it:
```objective-c
// All the space objects are going to be drawn.
cpSpace *space = cpSpaceNew();
CCPhysicsDebugNode *debugLayer = [CCPhysicsDebugNode debugNodeForCPSpace:space];
[self addChild:debugLayer z:10];

// to turn it off, just remove debugLayer from the scene graph, or set it as invisible. eg:
debugLayer.visible = NO;
```



### Limitations ###
Only supports Chipmunk. Box2d support is not planned for v2.1


## OpenGL ES 2.0 ##

TODO

## Cascading opacity and color ##

_Feature added in v2.1-rc0_

This feature propagates the opacity and color to its children.
Two new properties were added in the `CCRGBAProtocol` protocol:
```objective-c
@property (nonatomic) BOOL cascadeColor;
@property (nonatomic) BOOL cascadeOpacity;
```

If you enable them, then color and opacity will be propagated to its children. And their children will propagate it if those properties are enabled, and so on.

By default, those 2 properties are disabled in all nodes with the following exceptions:

* `CCMenu`, `CCLabelBMFont`, `CCMenuItemImage`: `opacity` and `color` and propagated in these 3 nodes.


## PVR v3 file format support ##

_Feature added in v2.1-beta, improved in v2.1-rc0_

Files generated with the new version of PVR SDK (PVR v3 file format) can be loaded in cocos2d.
By default, all images generated by PVRTexTool v3.3 or newer, will use the PVR v3 file format.

cocos2d will correctly set the premultiplied alpha value for the textures for PVR3 files.
```objective-c
// This function is NO longer needed for PVRv3
[CCTexture2D PVRImagesHavePremultipliedAlpha:bool];
```

## Xcode ##
_Feature added in v2.1-rc2_

`CoreText.Framework` needs to be added in "Link Binary with Libraries". Otherwise it won't link.
`CoreText` is needed to support dynamically loading TTF fonts in runtime.

![CoreText.Framework](https://lh6.googleusercontent.com/-TGrad3Uyttk/UY2EiijGi-I/AAAAAAAAuMg/LWYKRde4Xtc/s400/CoreTextFramework.png)


