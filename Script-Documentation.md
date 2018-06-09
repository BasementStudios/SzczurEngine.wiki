```
+-----------------------------+
| Legend:		      |
|			      |
| "Methods" example:	      |
| obj:myMethod()	      |
|			      |
| "Dot methods" example:      |
| World.myDotMethod()	      |
|			      |
| "Vars" example:	      |
| Input.myVar		      |
|		     	      |
+-----------------------------+
```
```
[ Input ]

Vars:
	Keyboard:
		> Key_W, Key_A ...
			... W, S, A, D, Space, Left, Right, Up, Down
	Mouse:
		// Empty

Dot methods:
	// When specific key on keyboard is kept | [_U] -> [_U]
	> bool isKept(Key)

	// When specific key on keyboard is pressed | [__] -> [_U]
	> bool isPressed(Key)

	// When specific key on keyboard is unkept | [__] -> [__]
	> bool isUnkept(Key)
	
	// When specific key on keyboard is released | [_U] -> [__]
	> bool isReleased(Key)
```
```
[ Script ]

Dot methods:
	> void runScript(string scriptPath)
```
```
[ World ]

Dot methods:
	// Get current scene
	> Scene& getScene() 

	// Get scene by name
	> Scene& getScene(string sceneName)

	// Set current scene
	> void setCurrentScene(Scene&) 

	// Set current scene by name
	> void setCurrentScene(string sceneName) 

	// Get holder to manage textures
	> &TextureDataHolder getTextureDataHolder()
```
```
[ World : TextureDataHolder ]

Methods:
	// Get data with texture loaded from specific path 
	// If [reload == true] system will reload texture 
	// even if it has been loaded before.
	// It texture isn't loaded system will load it autmatically
	> TextureData& getData(string texturePath, bool reload)
```
```
[ World : Scene ]

Methods:
	// Get entity from this scene by name
	> Entity& getEntity(name)

	// Add entity to this scene to specific group (e.g. "path") 
	> Entity& addEntity(group, name)

	// Clone entity with specific name
	> Entity& cloneEntity(name)

	// Clone specific entity 
	> Entity& cloneEntity(Entity)

	// Remove entity from scene by name
	> bool removeEntity(name)

	// Remove specific entity from scene
	> bool removeEntity(Entity)
```
```
[ World : Entity ]

Methods:
	// Get entity name
	string getName()

	// Set entity name
	void setName(string newName)

	// Get scene where entity is
	Scene& getScene()

	// Creating variables
	// e.g.
	local e = World.getScene():getEntity("myEntity")
	e.myVar = 10
	e.myPi = 3.14159
	e.hello = "Hello world"
	e.ImArray = {1,2,3.5, "string"}
	e.referere = e
	e.anyFunc = function hi(value) print(value) end
```
```
[ World : Components ]

Armature
	Methods:
	> void play(string animationName, int playTimes)
	> void fadeIn(string animationName, float fadeInTime, int playTimes)
	> void setFlipX(bool)
	> void setSpeed(float)
	> Entity& getEntity()

	Entity methods:
	> Armature& armature()
	> Armature& addArmatureComponent()
- - - - - - - - - - - - - - - - - - - - - - - - -
Base	
	Entity methods:
	> void move(Vec3 delta)
	> void setPosition(Vec3)
	> Vec3 getPosition()

	> void rotate(Vec3 delta)
	> void setRotation(Vec3)
	> Vec3 getRotation()

	> void scale(Vec3 delta)
	> void setScale(Vec3)
	> Vec3 getScale()

	> void setOrigin(Vec2)
	> Vec2 getOrigin()

- - - - - - - - - - - - - - - - - - - - - - - - -
Camera
	Methods:
	> Entity& getEntity()
    > void setVelocity(float)
    > float getVelocity()
    > void setSmoothness(float)
    > float getSmoothness()
    > void setLock(bool)
    > bool getLock()
    > void stickToPlayer()
    > void stickTo(Entity*)

	Entity methods:
	> Camera& camera()
	> Camera& addCameraComponent()

- - - - - - - - - - - - - - - - - - - - - - - - -
Interactable
	Methods:
    > void setDistance(float distance)
    > float getDistance()
    > void setHeight(float height)
    > float getHeight()
	> Entity& getEntity()

	Entity methods:
	> Interactable& interactable()
	> Interactable& addInteractableComponent()

	Entity callbacks:
	> void onInteraction()

- - - - - - - - - - - - - - - - - - - - - - - - -
Scriptable
	Methods:
	> string getFilePath()
	> void runScript(string path)
	> Entity& getEntity()

	Entity methods:
	> Scriptable& scriptable()
	> Scriptable& addScriptableComponent()

	Entity callbacks:
	> onUpdate(float dt)
	> onInit()
	> onChangeScene()

- - - - - - - - - - - - - - - - - - - - - - - - -
Sprite
	Methods:
	> void setTexture(string texturePath)
	> void setTextureData(TextureData&)
	> TextureData& getTextureData()
	> Vec2 getTextureSize()
	> Entity& getEntity()

	Entity methods:
	> Sprite& addSpriteComponent()
	> Sprite& sprite()

- - - - - - - - - - - - - - - - - - - - - - - - -
Trace
	Methods:
	> void pause();
	> void resume();
	> void setTimeline(int id);
	> void stop();
	> Entity& getEntity()

	Entity methods:
	> Trace& addTraceComponent()
	> Trace& trace()

- - - - - - - - - - - - - - - - - - - - - - - - -
!INCOMPLETE Trigger
	Methods:

	Entity methods:
```
```
!NEED_FIX [ Music ]

Dot methods:
    
    > void play(string playlistName)
    > void play(string playlistName, string fileName)

    > void pause()
    > void stop()

    > bool includes(string playlistName, string fileName)

    // PlayingModes:
    //   0 - Random,
    //   1 - Orderly,
    //   2 - Single
    > void setPlayingMode(string playlistName, int mode)

    > void setVolume(string playlistName, float volume)
    > void setVolume(string playlistName, float volume, string fileName)
    > void getVolume(string fileName)

    > RatMusic& get(string fileName)
    > RatMusic& getCurrentPlaying(string fileName)

    > void loadPlaylistFromJson(string playlistName)

    > void addPlaylist(string playlistName, string fileName, ...)

    > void addToPlaylist(string playlistName, string fileName, ...)

    > void removeFromPlaylist(string playlistName)
    > void removeFromPlaylist(string playlistName, string fileName)
    
    > Equalizer& getEqualizer(string fileName)
    > Reverb& getReverb(string fileName)
    > Echo& getEcho(string fileName)

    > void cleanEqualizer(string fileName)
    > void cleanReverb(string fileName)
    > void cleanEcho(string fileName)

    > void cleanEffects()
    
    > void setGlobalEffects()

```
```
[ Sound ]

Dot methods:
    
    > void load(string fileName)

    > bool newSound(string name, string fileName)

    > void eraseSounds() 
    > void eraseSingleSound(string fileName) 

    // Returns id of the Sound
    > int getSound(string fileName) 

    > void play() 
    > void pause() 
    > void stop()

    > void play(string fileName) 
    > void pause(string fileName) 
    > void stop(string fileName)  

    > void setVolume() 
    > void setPitch()

    > void setVolume(float value, string fileName) 
    > void setPitch(float value, string fileName)

    > void setLoop(bool loop, string fileName)  
    > bool getLoop(string fileName) 
    > void changeLoop(string fileName)  
    > void changeLoop()

    > int getSize() 

    > void setOffset(string fileName, float begineT, float endT) 
    > float getLength(string fileName) 
    > string getName(int id) 

```
```
[ AudioEffects ]

- - - - - - - - - - - - - - - - - - - - - - - - -
Equalizer

    Methods:

    // [Range: 50.0 - 800.0] [Default: 200.0]
    > void lowCutoff(float value)
    
    // [Range: 0.126 - 7.943] [Default: 1.0]
    > void lowGain(float value)


    // [Range: 200.0 - 3000.0] [Default: 500.0]
    > void lowMidCenter(float value)

    // [Range: 0.01 - 1.0] [Default: 1.0]
    > void lowMidWidth(float value)

    // [Range: 0.126 - 7.943] [Default: 1.0]
    > void lowMidGain(float value)


    // [Range: 1000.0 - 8000.0] [Default: 3000.0]
    > void highMidCenter(float value)

    // [Range: 0.01 - 1.0] [Default: 1.0]
    > void highMidWidth(float value)

    // [Range: 0.126 - 7.943] [Default: 1.0]
    > void highMidGain(float value)


    // [Range: 4000.0 - 16000.0] [Default: 6000.0]
    > void highCutoff(float value)

    // [Range: 0.0 - 0.207] [Default: 0.1]
    > void highGain(float value)

- - - - - - - - - - - - - - - - - - - - - - - - -
Reverb

    Methods:


    // [Range: 0.0 - 1.0] [Default: 1.0]
    > void density(float value)

    // [Range: 0.0 - 1.0] [Default: 1.0]
    > void diffusion(float value)

    // [Range: 0.0 - 1.0] [Default: 0.32]
    > void gain(float value)

    // [Range: 0.0 - 1.0] [Default: 0.89]
    > void gainHf(float value)

    // [Range: 0.1 - 20.0] [Default: 1.49]
    > void decayTime(float value)

    // [Range: 0.1 - 2.0] [Default: 0.83]
    > void decayHfRatio(float value)

    // [Range: 0.0 - 3.16] [Default: 0.05]
    > void reflectionsGain(float value) 

    // [Range: 0.0 - 0.3] [Default: 0.007]
    > void reflectionsDelay(float value)

    // [Range: 0.0 - 0.1] [Default: 0.011]
    > void lateReverbDelay(float value)

    // [Range: 0.0 - 10.0] [Default: 1.26]
    > void lateReverbGain(float value)

    // [Range: 0.892 - 1.0] [Default: 0.994]
    > void airAbsorptionGainHf(float value)

    // [Range: 0.0 - 10.0] [Default: 0.0]
    > void roomRolloffFactor(float value)

    // [Default: true]
    > void decayHfLimit(bool value)

- - - - - - - - - - - - - - - - - - - - - - - - -
Echo

    Methods:

    // [Range: 0.0 - 0.207] [Default: 0.1]
    > void delay(float value)

    // [Range: 0.0 - 0.404] [Default: 0.1]
    > void lrDelay(float value)

    // [Range: 0.0 - 0.99] [Default: 0.5]
    > void damping(float value)

    // [Range: 0.0 - 1.0] [Default: 0.5]
    > void feedback(float value)

    // [Range: -1.0 - 1.0] [Default: -1.0]
    > void spread(float value)

- - - - - - - - - - - - - - - - - - - - - - - - -

```
```
[ Detail : Clock ]

    // Example of using:
    local clock = Utility.Clock.new()
    clock:restart()
    if clock:elapsed() > 5.00 then print("5 seconds after restart") end

```