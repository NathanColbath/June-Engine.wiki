# EngineServices Class

## Overview
The `EngineServices` class is a central utility within the game engine architecture, responsible for managing core services like rendering, entity management, scene handling, and more. It simplifies the process of interacting with essential game components by providing static access to various subsystems.

## Purpose
The `EngineServices` class is designed to provide a unified interface for accessing key game engine services. By centralizing access to these services, it reduces the need to directly reference individual subsystems, ensuring that all components are correctly initialized and accessible throughout the game lifecycle.

### Key Services Managed by EngineServices:
- **EntityManager**: Handles all game entities, including their creation, deletion, and management.
- **SceneManager**: Manages game scenes, including loading, transitioning, and maintaining active scenes.
- **Renderer**: Responsible for drawing objects to the screen, applying shaders, and handling frame buffers.
- **ScriptEngine**: Executes game scripts, allowing for dynamic behavior and custom scripting.
- **ResourceManager**: Manages loading, storing, and retrieving game assets like textures and sounds.
- **ImGuiLayer**: Provides ImGui-based UI rendering functionality.
- **Log**: Handles logging events, warnings, and errors during runtime.
- **Window**: Represents the game window, including initialization, resizing, and windowing behavior.
- **Camera**: Provides access to the current camera in the active scene, controlling the view perspective.
- **FrameBuffer**: Allows attachment of frame buffers for custom rendering and post-processing effects.

## Methods

### Setters
The following methods allow you to assign values to various components within the `EngineServices` class:
- `setSceneManager(SceneManager lm)`: Sets the `SceneManager` used by the engine.
- `setEntityManager(EntityManager em)`: Sets the `EntityManager` for managing game entities.
- `setRenderer(Renderer r)`: Sets the `Renderer` for drawing on the screen.
- `setScriptEngine(ScriptEngine se)`: Sets the `ScriptEngine` for executing game scripts.
- `setResourceManager(ResourceManager rm)`: Sets the `ResourceManager` for asset management.
- `setImGuiLayer(ImGuiLayer imGuiLayer)`: Sets the `ImGuiLayer` for UI rendering.
- `setLog(Log log)`: Sets the `Log` instance for logging messages.
- `setWindow(Window window)`: Sets the game window reference.
  
### Getters
The following static methods allow you to access the current instances of various components:
- `entityManager()`: Returns the `EntityManager`.
- `sceneManager()`: Returns the `SceneManager`.
- `renderer()`: Returns the `Renderer`.
- `scriptEngine()`: Returns the `ScriptEngine`.
- `resourceManager()`: Returns the `ResourceManager`.
- `imGuiLayer()`: Returns the `ImGuiLayer`.
- `log()`: Returns the `Log`.
- `window()`: Returns the `Window`.
- `getCurrentCamera()`: Returns the current camera from the active scene.

### Other Methods
- `attachFrameBuffer(FrameBuffer buffer)`: Attaches a frame buffer to the core for custom rendering.

## Sequence Diagram
The following sequence diagram visualizes the interactions between the `EngineServices` class and other game subsystems during initialization and interaction. It shows how different components are connected and how `EngineServices` interacts with them.

# EngineServices Sequence Diagram (ASCII)

```plaintext
+-----------------+        +------------+       +----------------+       +----------------+
| EngineServices  |        |    Core    |       |  SceneManager  |       |  EntityManager |
+-----------------+        +------------+       +----------------+       +----------------+
        |                        |                       |                        |
        |----> Initialize ------->|                       |                        |
        |                        |----> Set services --->|                        |
        |                        |<---- Core Initialized-|                        |
        |<-- Set Scene Manager --|                       |                        |
        |                        |                       |                        |
        |<-- Set Entity Manager --|                       |                        |
        |                        |                       |                        |
        |<-- Set Renderer --------|                       |                        |
        |                        |                       |                        |
        |<-- Set Script Engine ---|                       |                        |
        |                        |                       |                        |
        |<-- Set Resource Manager-|                       |                        |
        |                        |                       |                        |
        |<-- Set ImGuiLayer ------|                       |                        |
        |                        |                       |                        |
        |<-- Set Log -------------|                       |                        |
        |                        |                       |                        |
        |<-- Set Window --------- |                       |                        |
        |                        |                       |                        |
        |<-- Attach FrameBuffer -|                       |                        |
        |                        |                       |                        |
        |----> Interact with ---->|                       |                        |
        |<--- Return Services --- |                       |                        |
        |                        |                       |                        |
        |<-- Get Current Camera --|                       |                        |
        |                        |                       |                        |
+-----------------+        +------------+       +----------------+       +----------------+
|   Renderer      |        |  Window    |       |   Camera       |       |  FrameBuffer   |
+-----------------+        +------------+       +----------------+       +----------------+
```

## Example Usage
To use `EngineServices` to initialize and manage game components, you can follow this example:

```java
// Create an instance of Core
Core core = new Core();

// Initialize EngineServices with Core
EngineServices engineServices = new EngineServices(core);

// Set up managers and services
engineServices.setRenderer(new Renderer());
engineServices.setSceneManager(new SceneManager());
engineServices.setEntityManager(new EntityManager());
engineServices.setScriptEngine(new ScriptEngine());
engineServices.setResourceManager(new ResourceManager());
engineServices.setImGuiLayer(new ImGuiLayer());
engineServices.setLog(new Log());
engineServices.setWindow(new Window());

// Access and utilize services
Renderer renderer = EngineServices.renderer();
SceneManager sceneManager = EngineServices.sceneManager();
