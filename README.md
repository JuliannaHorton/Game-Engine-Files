# Game-Engine-Files
This is  a collection of my files from my Game Engine that I created over the course of 2 quarters at DePaul. Will be uploading somehthing soon that can be ran, but for now this is good for reference. Below is some more info on different systems

## Introduction
Over 6 months I developed a custom game engine from scratch, utilizing C++ and Direct X 11. To test this Engine I also built a game inside of my engine (this is the video below). 

This project required the development of a variety of systems, such as Asset Management, Collisions, and Lighting. Each of these systems required planning and direct application of Object Oriented Programming Principles, not only to make them work, but to make them scalable and usable for other programmers. I designed the Engine with the idea that other developers or 'Users' might also be using it. 

Keeping my OOP principles in mind, I had to ask questions such as: 

*What would be the appropriate Data Structure here?*

*What features and values would my 'Users' want access to?*

*Is there a design pattern I can use to make this more efficient, scalable, or even readable for other developers?*

Below I will be going over these key features and systems, while emphasizing how they work and why that design was chosen, as well as areas I would like to improve. Its not a perfect Engine of course, but I believe it was and continues to be a good exercise in how a real system or tool might work

## GameObject Management

### Overview
The Game Object Management System provides a flexible way to manage how game objects are created and interact with the engine's core systems. It uses a component-like approach through inheritable traits, including **Update**, **Draw**, **Input**, **Alarm**, and **Collision**, allowing each game object to be registered and deregistered. These traits are managed independently by dedicated managers within the Scene.

This system is built around three ideas:

**Selective Registration:** Each game object can be independently registered or deregistered, both from a scene and for individual traits, ensuring that only the objects requiring specific functionalities are processed. This avoids unnecessary updates and rendering operations while allowing developers to control how their objects interact within the scene they are creating.

**Centralized Scene Management:** Each trait has a dedicated manager responsible for storing and processing registered objects. The Scene coordinates these managers, invoking their respective operations during the game loop. This separates the responsibilities of updating, rendering, handling input, managing alarms, and processing collisions from the game objects themselves.

**Controlled Registration:** A Command Pattern queues registration and deregistration requests for the Scene to process, allowing developers control over which traits a GameObject has and whether it is active within a Scene, while also allowing internal control over these operations, including when a command is processed. Additionally, the Attorney Pattern provides controlled access to internal engine operations, maintaining encapsulation and consistency throughout the object's lifecycle and game loop.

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

Here is some Diagrams of the system: 

## Command Pattern - Registration Flow

```mermaid
flowchart TD
    A["GameObject / Trait"]
    B["Submit Registration or Deregistration"]
    C["SceneAttorney"]
    D["Scene::SubmitCommand()"]
    E["SceneRegister Command Queue"]
    F["Scene::Update()"]
    G["Execute Commands in FIFO Order"]
    H["Registration / Deregistration Command"]
    I["Scene Registration Function"]
    J["Appropriate Manager"]
    K["Manager Collection Updated"]
    L["Managers Process Registered Objects"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
```



