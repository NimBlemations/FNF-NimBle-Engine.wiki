With how I coded things, preloading is pretty simple! Just two simple functions:
* Paths.preloadGraphic(key:String, library:String, gpuRender:Bool);
* Paths.preloadSound(path:String, key:String, library:String);

The images and sounds will clear after going into another state, but this is pretty useful for if you are to load more images or sounds in the current state later on!

The preloadGraphic function will even load the XML into the graphic! Now how handy is that?

Speaking of images and sounds clearing, you can also prevent them from clearing by using Paths.excludeAsset(key), that will prevent whatever image or sound has the path of key from being cleared from memory, which means you don't have to load them again!

_...Although you can just pre-set what can't be cleared from memory by changing what's in Paths.dumpExclusions in source..._