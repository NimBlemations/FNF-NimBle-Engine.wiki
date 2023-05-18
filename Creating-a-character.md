**(CHARACTER FILE STUFF STILL IN DEVELOPMENT!!!)**

Well, for now, to create a character, you have to hard-code it.

the usual:
* tex = Paths.getSparrowAtlas(blahblah);
* frames = tex;
* quickAnimAdd(whateverTheHell); ...
* _(IF YOU HAVE OFFSET FILE [(curCharacter)Offsets.txt])_ loadOffsetFile(curCharacter);
* _(IF YOU HAVE CAMERA OFFSET FILE [(curCharacter)CamOffsets.txt])_ loadCamOffsetFile(curCharacter);
* (OPTIONAL) barColor = 0xFFFFFFFF; (Can be any color, this is white)
* playAnim(whateverAnim); (Usually 'idle')

This is tedious, but will have to do until character files are coded in.