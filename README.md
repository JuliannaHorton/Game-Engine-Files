
# Game-Engine-Files
This repository is a collection of source files from Polliwog, a custom game engine I built over two quarters at DePaul University (There should also be release with a runnable build of the Game Demo soon as well). I named it after the transitional stage between a tadpole and an adult frog (the idea was that this being my first engine marks a major step in my growth as a software engineer... although in hindsight, typing out "Polliwog" across dozens of files taught me the value of shorter project names).

Note: I took classes for programming graphics and game engines, because of this I transferred some files over from these classes that my professor André Berthiaume had provided. Due to this there may be files, such as 'FreezeTime' in my Game Engine code, as well as some of the files relating to 'Graphic Objects' and 'Shaders' in my Graphics Code that Prof. Berthiaume wrote. In these cases you will see his name appear at the top of the file. Prof. Berthiaume also served as my instructor and advisor throughout the development of this project, providing feedback and guidance on planning out the system architecture,

## Introduction
Over 6 months I developed a custom game engine from scratch, utilizing C++ and Direct X 11. To test this Engine I also built a game inside of my engine (Click the image below to watch a Demo on YouTube). 

This project required the development of a variety of systems, such as Asset Management, Collisions, and Lighting. Each of these systems required planning and direct application of Object Oriented Programming Principles, not only to make them work, but to make them scalable and usable for other programmers. I designed the Engine with the idea that other developers or 'Users' might also be using it. 

Keeping my OOP principles in mind, I had to ask questions such as: 

* *What would be the appropriate Data Structure here?*

* *What features and values would my 'Users' want access to?*

* *Is there a design pattern I can use to make this more efficient, scalable, or even readable for other developers?*

Below I will be going over these key features and systems, while emphasizing how they work and why that design was chosen, as well as areas I would like to improve. Its not a perfect Engine of course, but I believe it was and continues to be a good exercise in how a real system or tool might work

[![Game Engine Demo](https://github.com/user-attachments/assets/aa21d717-ab41-46aa-a1c9-36f2eda2f443)](https://www.youtube.com/watch?v=XUxvqQykrSw)

## GameObject Management

### Overview
The Game Object Management System provides a flexible way to manage how game objects are created and interact with the engine's core systems. It uses a component-like approach through inheritable traits, including **Update**, **Draw**, **Input**, **Alarm**, and **Collision**, allowing each game object to be registered and deregistered. These traits are managed independently by dedicated managers within the Scene.

This system is built around three ideas:

* **Selective Registration:** Each game object can be independently registered or deregistered, both from a scene and for individual traits, ensuring that only the objects requiring specific functionalities are processed. This avoids unnecessary updates and rendering operations while allowing developers to control how their objects interact within the scene they are creating.

* **Centralized Scene Management:** Each trait has a dedicated manager responsible for storing and processing registered objects. The Scene coordinates these managers, invoking their respective operations during the game loop. This separates the responsibilities of updating, rendering, handling input, managing alarms, and processing collisions from the game objects themselves.

* **Controlled Registration:** A Command Pattern queues registration and deregistration requests for the Scene to process, allowing developers control over which traits a GameObject has and whether it is active within a Scene, while also allowing internal control over these operations, including when a command is processed. Additionally, the Attorney Pattern provides controlled access to internal engine operations, maintaining encapsulation and consistency throughout the object's lifecycle and game loop.

### How the system works
As mentioned above, the Game Object Management System is built around a collection of inheritable traits, each representing a specific type of functionality that a game object can use. These include Drawable, Updatable, Inputable, Alarmable, and Collidable. The GameObject class inherits from these traits, allowing user-created objects to access the functionality they need while independently registering and deregistering each trait with the engine.

For example, a game object that needs to move and render itself can register for Updatable and Drawable traits, while an object that only needs inputs can register for the Inputable trait. Any of these traits can also be deregistered at any time. This allows developers to choose which engine systems their objects participate in, rather than requiring each object to perform these operations and checking itself whether it should be active in the first place.

Furthermore, if a developer was creating a Tank object for their game they might Register and Update the tank like this:
```cpp
Tank::Tank()
{
    // Initialize tank variables
    speed = 10.0f;
}

void Tank::SceneEntry() // Gets called as the tank enters the Scene
{
    // Sends a request to the Scene to register the Tank as an Updatable
    SubmitUpdateRegistration();
}

void Tank::SceneExit()
{
    // Sends a request to the Scene to deregister the Tank
    SubmitUpdateDeregistration();
}

void Tank::Update() // Will be called every frame once registered by the Scene
{
    // User code...
}
```
The responsibility for processing these traits is separated from the objects themselves. Each trait has a dedicated manager that stores and processes its registered objects, while the Scene coordinates these managers during the game loop. Below is the Drawable Manager, as an example:

```cpp
class Drawable;

class DrawManager
{
private:
    // Data Structure: lists
    using StorageList = std::list<Drawable*>;
    StorageList storageList;

public:
    DrawManager() = default;
    DrawManager(const DrawManager&) = delete;
    DrawManager& operator=(const DrawManager&) = delete;
    ~DrawManager() = default;

    using StorageListRef = StorageList::iterator;

    //
    // Scene Registration
    //
    void Register(Drawable* drawing, StorageListRef& ref);
    void Deregister(const StorageListRef& ref);
    void ProcessElements();
};

void DrawManager::Register(Drawable* draw, StorageListRef& ref)
{
    ref = storageList.insert(storageList.end(), draw);
    DrawAttorney::GameLoop::SetDelete(draw, ref);
}

void DrawManager::Deregister(const StorageListRef& ref)
{
    storageList.erase(ref);
}

void DrawManager::ProcessElements()
{
    for (auto& drawing : storageList)
    {
        // Accesses Draw() inside the main engine
        // DrawAttorney::GameLoop::Draw(drawing);
    }

    ... // Draw 2D loop for 2D objects, that need to be rendered after 3D
}
```
The DrawManager is responsible for storing registered Drawable objects and processing them when the scene is rendered. Similar managers handle updates, alarms, input, and collisions. This separation allows each manager to focus on a single responsibility without needing to understand how the other traits operate.

Finally, the Scene acts as the central coordinator for these systems. It maintains the managers, processes queued registration commands, and invokes the appropriate processing functions during the game loop. This architecture separates the implementation of individual game objects from the systems responsible for processing them.

### Centralized Scene Management and Registration

As previously discussed the Scene class is responsible for coordinating between the different Game Object trait managers. Rather than requiring individual game objects to manage their own execution, the Scene maintains these managers, handles their registration requests, and determines when each manager is processed while the game runs. 

For example, here is the Scene code, where you can see:

```cpp
class Scene
{
    friend class SceneAttorney;

public:
    // ... Constructors

    // The User defines these in their own scene
    virtual void Intialize() = 0;
    virtual void SceneEnd() = 0;

    // ... Code Related to Camera Operations

    // ... Code Related to Collision Processing

private:
    //
    // Game Object Trait Managers
    //
    UpdateManager myUpdates;
    DrawManager myDrawings;
    AlarmManager myAlarms;
    CollisionManager myCollisions;
    KeyboardManager myInputs;
    MouseManager myMouseInputs;
    CameraManager myCamMan;

    SceneRegister myRegister;

    //
    // Updates and Draws all the specified managers above
    // Called by main Engine
    //
    void Update();
    void Draw();

    void SubmitCommand(SceneCommand* cmd);

    void Register(Updatable*, UpdateManager::StorageListRef& deleteMe);
    void Deregister(const UpdateManager::StorageListRef& ref);

    ... // Many More Registration and Deregistration Commands

    ... // Scene Related Variables
};

void Scene::Update() // Updates every frame, Processing each GameObject's trait
{
    myRegister.executeCommands(); // Executes Registration Commands

    // Loops through each GameObjects trait commands
    myAlarms.ProcessAlarms();
    myUpdates.ProcessElements();
    myInputs.ProcessKeyEvents();
    myMouseInputs.ProcessKeyEvents();
    myCollisions.ProcessCollisions();
}

void Scene::Draw() // Draws every frame, Rendering each Drawable object
{
    myDrawings.ProcessElements();
}

void Scene::SubmitCommand(SceneCommand* cmd)
{
    myRegister.addCommand(cmd); // Adds Registration Commands to Queue
}
```

Essentially every frame the main Engine will call Update and Draw on the currently active scene, where the Scene will then call Update and Draw on each Game Object currently active in the scene, looping through each Game Objects registered traits as well. 

Each manager is responsible for its own collection and processing logic. The UpdateManager, for example, handles registered Updatable objects, while the DrawManager handles registered Drawable objects. Other managers follow the same general principle for their respective responsibilities. This keeps each traits collection of objects seperate from the scene itself. 

This design keeps the individual game objects relatively independent of the engine's code. A 'User' can create a Game Object and defines how it behaves,  while internal managers keep track of which objects hold specifc traits and the scene determines when each behavior is invoked. 

### Registration and Command Pattern

To organize and handle the registration and deregistration system, I chose to use the Command Pattern. This helps prevent manager collections from being modified while they are actively being processed. It does this by placing registration requests into a command queue, where each command is executed individually in the order it was submitted. Additionally, keeping each command in its own class and file helps separate and organize the different registration operations.

During gameplay, objects may request registration changes at any time. For example, a Tank might create a Bullet during its update, or a collision might cause an existing object to request removal from the Scene. If these requests immediately modified a manager's collection, they could interfere with the manager's current iteration, potentially resulting in invalid iterators, unexpected behavior, or the game to crash. 

The registration and deregistration requests system prevents this as each is command is submitted and stored in the Scene's command queue. Rather than executing immediately, these commands will be processed at the beginning of the Scene's next update cycle, before the managers begin processing their collections, and in order of when the request came in. 

This provides a centralized and predictable point for handling registration changes, ensuring that manager collections remain undisturbed while their objects are being processed. It also separates the responsibility of requesting an operation from actually executing it, allowing GameObjects to communicate their desired changes without needing direct access to the managers.

Ultimately, the Command Pattern helps maintain stability throughout the game loop while giving developers the flexibility to dynamically register and deregister objects during gameplay.


## Asset Management

### Overview
The asset management system provides a centralized way to load, store, retrieve, and manage assets throughout the game engine. It uses dedicated managers for different resources, these include: **models**, **textures**, and **shaders**.

This system is built around three ideas:

* **Centralized Resource Management:** Each asset type has its own class and is registered, stored, and retrieved through dedicated managers

* **Accessibility:** These managers are Singleton-based, providing a globally accessible interface that allows developers to retrieve assets at any time for the objects and systems they create (Note: I understand the controversy around Singletons, but stick with me and I'll explain this choice more below)

* **Controlled Lifecycle Management:** An Attorney-Pattern restricts access to sensitive operations. This allows the engine to strictly control the initialization and termination of assets, while keeping those operations entirely inaccessible to general users through the managers' public interfaces.

All of this maintains a management system that prioritizes ease of use for developers while maintaining centralized control over private engine-level resources.

### How the system works

As mentioned above, each asset type has its own dedicated asset class and manager. The asset class is responsible for holding the data associated with an individual asset, along with any relevant default values. The corresponding manager handles the loading, storage, and retrieval of assets requested by the User.

For example, Texture represents an individual texture resource, while TextureManager manages the collection of textures available to the application. This separation of responsibilities allows each asset type to be managed independently. Below you can see the header files of the Texture and Texture manager classes. 


```cpp 
class Texture
{
public:

    // ... Constructors

    // ... Extra Methods

    int getWidth() { return width; };
    int getHeight() { return height; };

    const WCHAR* Texture::getName();

private:

    //
    // Texture Data
    //
    ID3D11ShaderResourceView* mpTextureRV;
    ID3D11SamplerState* mpSampler;

    // ... Constructors

    int width;
    int height;

    const WCHAR* assetName;
};

class TextureManager
{
    friend class AssetAttorney;

public:

    enum class DefaultTextures
    {
        PolliwogDefaultTexture,
        PolliwogBubbleTexture,
        PolliwogTextTexture,
    };

private:

    //
    // Singleton
    //
    static TextureManager* ptrInstance;

    static TextureManager& Instance()
    {
        if (ptrInstance == nullptr)
            ptrInstance = new TextureManager();

        return *ptrInstance;
    }

    // Called by Engine when program exits
    static void Terminate();

    //
    // Methods for loading and getting Assets
    //
    // Also in public, so 'User' can call these methods via Singleton
    //
    void privLoad(std::string, std::wstring); // key name, renderfile
    void privLoad(std::string, Vect Color);   // key name, renderfile

    Texture* privGet(std::string name);
    Texture* privGet(DefaultTextures);

    // Called privately by Engine when program first runs
    static void privLoadDefaultResources();

    // ... Extra Methods

    //
    // Data Structure: HashTable
    // Stores loaded Models with a key string
    //
    static std::map<std::string, Texture*> textureMap;

    // Default Path used, so 'Users' won't need to use it
    const std::wstring defaultPath = L"../Assets/Textures/";

public:

    // ... 'User' accessible methods via Singleton
};
```

### Singleton-based global access
The use of the Singleton pattern can be contentious. Despite, providing convenient, globally accessible methods, it can also introduce tight coupling and hidden dependencies between systems. However, in the context of my engine, the pattern serves a specific purpose that helps support other developers.

My Engine system is divided into two distinct levels: the Engine-level, which I develop and maintain, and the Game-level, where Game Developers can implement their own gameplay and supporting systems. Since I cannot predict where or how a developer may need to access a previously loaded asset, requiring assets to be passed explicitly through constructors or other dependency pathways could impose unnecessary restrictions on how new systems are designed and integrated.

For example, I expect 'Users' to create thier own game objects and gameplay systems, as they develop their games. This will require access to assets across their own system. Since I cannot predict what these systems or objects will be, the Singleton not only allows convient access for developers, but also allows them to develop their game completely seperate from the Engine-level code.

Therefore, the Singleton pattern is not used merely for convenience, but as a deliberate design choice to support extensibility at the Game level. By providing a consistent, centralized point of access to loaded assets, the system reduces integration overhead and gives developers greater flexibility when introducing new systems without modifying the Engine's existing architecture.

### Centralized resource storage
Each Asset Manager maintains a collection of its corresponding asset with a Hash_Map. This allows each individula asset to be easily identified with a key string. 

```cpp
static std::map<std::string, Texture*> textureMap;
```

This allows models to be retrieved by name rather than by file path or by knowledge of their construction process.
I understand there are more effeicient ways, I could have stored each asset, but I went with Hash_Maps for their conveince, as I know remembering a name would be much easier for both me and other developers. 

### Controlled initialization and termination through AssetAttorney

The AssetAttorney provides a restricted access to engine-level operations, including loading default resources and terminating asset managers.

The managers keep these operations private, only granting access to the main Engine class class via the Asset Attorney, creating a distinction between ordinary asset access and control over the asset system's lifecycle.

This way the initialization and cleanup process is completely seperate from 'Users'.


## Collision System

### Overview

The Collision Management System provides a flexible way for game objects to detect and respond to collisions with other objects in the engine. It uses an inheritable Game Object trait called Collidable that allows Game Objects to register themselves with the collision system. This allows 'Users' to define its volume type and to define what the object should do once it collides. 

The system supports three different types of collision volumes: Bounding Spheres (BSphere), Axis-Aligned Bounding Boxes (AABB), and Oriented Bounding Boxes (OBB). Each volume provides a different approach to representing an object's physical boundaries, allowing developers to choose between simpler collision checks and more precise geometric testing.

Key Ideas in this system:

* **Layered Collision Detection:** To reduce expensive collision calculations, the system uses multiple stages of testing rather than immediately checking every individual object. First, a group-level AABB checks for potential collisions between groups. If the groups overlap, individual Bounding Spheres are tested, since sphere intersection tests are cheaper than box tests. Finally, only objects that pass both checks undergo a detailed collision test using their assigned collision volumes.

* **Polymorphic Collision Detection:** The Collision Volume classes use the Visitor Pattern to determine which intersection algorithm should be executed based on the types of the two volumes being tested. This allows different combinations of collision volumes to be tested without requiring a single large collection of conditional statements.

* **Centralized Collision Management:** Like other Game Object traits, Collidables are stored and handled in a CollisionManager. This manages collections of registered collidable objects and processes collision test commands.

### How the System Works

As mentioned above, the collision system is divided into several stages. Game objects first identify themselves as Collidable, which will register them with the appropriate collision group, and update their collision data. The CollisionManager then handles the testing process, using increasingly precise collision checks to determine which objects are actually intersecting.

### Layered Collision Detection: 

Before performing detailed collision tests between individual objects, the system uses a broad-phase approach to reduce the number of potential collisions. This responsibility is handled by the CollidableGroup class.

Each collision group maintains a collection of registered Collidable objects, along with two AABB volumes. The theBox variable below represents the overall bounding box of the entire collision group, while TestBox is used as temporary storage when calculating the group's boundaries.


```cpp
class CollidableGroup
{
private:

    using CollidableCollection =
        std::list<Collidable*>;

    CollidableCollection ColCollection;

    // For calculating group AABB box
    CollisionAABB* theBox;
    CollisionAABB* TestBox;

public:

    void ComputeBox();

    // Register a gameobject to a collidable group
    void Register(
        Collidable* col,
        ColCollectionRef& ref);

    // Deregister a gameobject from a collidable group
    void Deregister(
        const ColCollectionRef& ref);
};

void CollidableGroup::ComputeBox()
{
    auto Col = ColCollection.begin();

    const CollisionBSphere& Sphere1 =
        (*Col)->GetDefaultBSphere();

    theBox->ComputeData(Sphere1);

    ++Col;

    while (Col != ColCollection.end())
    {
        TestBox->ComputeData((*Col)->GetDefaultBSphere());
        theBox->CombineValues(*TestBox);

        ++Col;
    }
}
```

The CombineValues() function expands the group's minimum and maximum coordinates whenever another object's boundaries extend beyond the current group boundaries. This produces one large AABB that contains all the Bounding Spheres belonging to the group.

The purpose of this approach is to provide a broad-phase boundary that can be tested before checking individual objects. If two group-level bounding boxes do not intersect, there is no need to perform detailed collision checks between the objects contained in those groups.

This helps reduce unnecessary collision calculations, particularly when a scene contains many objects distributed across different areas.

### Polymorphic Collision Detection: 
Once the broad-phase checks identify potentially intersecting groups, the system can perform more detailed collision tests between individual objects. These tests use the collision volume selected by each object.

The CollisionVolume class defines the common interface for all collision volume types:

```cpp
class CollisionVolume
{
public:

    virtual void ComputeData(
        const Model* mod,
        const Matrix& mat) = 0;

    virtual void DebugView(const Vect& col) const = 0;

    virtual bool IntersectAccept(
        const CollisionVolume& other) const = 0;

    virtual bool IntersectVisit(
        const CollisionBSphere& other) const = 0;

    // Both AABB Bounding Box and OBB Bouding Box inherit from 'CollisionBox'
    virtual bool IntersectVisit(
        const CollisionBox& other) const = 0;

    virtual ~CollisionVolume() = default;
};
```

Each derived collision volume implements these functions according to its specific representation. The system uses polymorphism and the Visitor Pattern to determine which intersection function should be executed.

For example, when an AABB is tested against an OBB, the system eventually calls:

```cpp
bool CollisionAABB::IntersectVisit(
    const CollisionOBB& other) const
{

    return MathTools::Intersect(other, *this);

}
```
This allows each Collision to be directly taken to its correct calculation, despite the variety of volumes and calculations needed between each one. MathTools is where these calculations take place, providing a centralized location for all math computations needed.



