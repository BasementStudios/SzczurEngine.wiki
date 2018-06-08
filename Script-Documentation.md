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