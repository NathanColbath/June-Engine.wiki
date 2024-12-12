# Core Class Documentation

## Overview
The `Core` class serves as the engine's backbone, managing initialization, the game loop, rendering, and cleanup. It ties together subsystems like rendering, scripting, scene management, and input handling, ensuring a smooth game development workflow.

---

## Features

### Core Responsibilities
1. **Initialization**:
   - Sets up GLFW, OpenGL, and key engine subsystems.
   - Registers asset types and resources.
2. **Main Update Loop**:
   - Handles rendering, input processing, and game logic updates.
   - Tracks frame timing (delta time).
3. **Resource Cleanup**:
   - Frees memory and cleans up resources on shutdown.

---

## Workflow Overview

### Initialization
- **Key Methods**:
  - `initCore()`: Initializes GLFW, OpenGL, and subsystems like `Renderer` and `SceneManager`.
  - `registerResourceTypes()`: Maps asset types (e.g., shaders, textures) to their directories.

### Main Update Loop (`run()`)
- Polls events via GLFW.
- Renders scenes and entities using `Renderer`.
- Updates scenes and entities based on delta time (`dt`).
- Updates ImGui debug interface.
- Swaps OpenGL buffers for display.

### Cleanup
- Frees GLFW callbacks and destroys the render window.
- Cleans up subsystems like `ScriptEngine` and `SceneManager`.

---

## Sequence Diagram: `run()` Method

```plaintext
+--------------------+      +---------------+        +----------------+
| Core.run()         |      | GLFW/OpenGL   |        | SceneManager   |
|--------------------|      |---------------|        |----------------|
| Init Time Tracking |      |               |        |                |
| Poll Events        | ---> | glfwPollEvents|        |                |
| Bind Framebuffer   | ---> | Render Scene   | --->  | Update Scene    |
| Clear Screen       |      |               |        |                |
| Render Entities    | ---> | Swap Buffers  | --->  | Update Entities |
| Update ImGui Layer |      |               |        |                |
| Track Delta Time   |<---------------------------------------------|
+--------------------+      +---------------+        +----------------+
```

---

## Example Usage

### Basic Game Setup
```java
import june.core.Core;
import june.core.Window;
import june.util.Log;

public class MainGame {
    public static void main(String[] args) {
        Core core = new Core();

        // Set up the render window
        Window window = Window.create(1280, 720, "My Game");
        core.setWindow(window);

        // Attach a logger
        Log log = new Log();
        core.setLog(log);

        // Initialize and run the engine
        core.initCore();
        core.run();
    }
}
```

---

## Advanced Notes

1. **Custom Callbacks**:
   - Override input callbacks for custom input handling.
2. **Extending the Renderer**:
   - Add support for new shaders or rendering features.
3. **Scripting Integration**:
   - Use the `ScriptEngine` for custom game logic scripting.
4. **Debugging**:
   - Use ImGui for real-time debugging and performance metrics.

---

