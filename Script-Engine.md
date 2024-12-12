# ScriptEngine Class: A Dynamic Scripting Solution for Game Engines

## Introduction

The `ScriptEngine` class provides a powerful solution for integrating dynamic scripting into your game engine. It allows game developers to write and execute custom logic through Java-based scripts, enabling dynamic game behavior without modifying the core engine code. This class supports the compilation, management, and loading of scripts, making it an essential part of any game engine that requires flexible game logic.

In this article, we will explore how the `ScriptEngine` class works, its primary functionalities, and how to integrate it into a game development workflow.

## Purpose of the ScriptEngine

The `ScriptEngine` class is designed to handle the compilation, registration, and runtime execution of scripts. It compiles Java source code into bytecode, stores the compiled scripts in a specified directory, and dynamically loads them when required. This allows game logic, AI behavior, and other dynamic aspects of a game to be scripted externally, making them easier to modify and extend.

### Key Features:
- **Compile Java Source**: The engine can compile Java source code into bytecode using the system’s Java compiler.
- **Dynamic Script Loading**: Compiled scripts are loaded dynamically using reflection, enabling runtime modifications to game behavior.
- **Script Management**: The engine maintains a list of registered scripts and ensures that each script is only compiled once.
- **Custom Script Execution**: Loaded scripts are instantiated as `ScriptableComponent` objects that can be executed and interact with the game engine.

## Core Methods

### `setCompiledDir(String dir)`
This method sets the directory where compiled scripts will be stored. If the directory doesn’t exist, it will be created. The directory is also made hidden for better organization, ensuring that only necessary files are visible.

### `setWriteCompile(boolean writeCompile)`
Enables or disables the automatic writing of compiled source code to the disk before compilation. When set to true, the engine writes the Java source code before compiling it. This is particularly useful when working with live scripts or during debugging.

### `compile(JuneScript jScript)`
This method compiles the provided `JuneScript` if it has not been compiled already. The system’s Java compiler is used, and the bytecode is saved in the directory specified by `setCompiledDir`. If the compilation is successful, the script is marked as compiled.

### `loadScript(JuneScript jScript)`
This method dynamically loads a compiled script into the game engine. If the script has been compiled, it uses a `URLClassLoader` to load the script class at runtime. The class is then instantiated as a `ScriptableComponent`, which can be executed within the game.

### `clean()`
This method is a placeholder for future resource cleanup or additional logic related to script management. Currently, it does nothing but can be expanded for specific cleanup operations.

### `readFile(String filename)`
Reads the content of a file (usually the source code of a script) and returns it as a string. This is used for loading the script before compilation.

### `getScripts()`
Returns the list of `JuneScript` objects that have been registered with the engine. This is useful for tracking and managing all scripts loaded into the engine.

## Example Usage

Below is an example that demonstrates how to use the `ScriptEngine` class to compile and load a script dynamically:

```java
// Initialize ScriptEngine
ScriptEngine scriptEngine = new ScriptEngine();

// Set the directory for compiled scripts
scriptEngine.setCompiledDir("path/to/scripts");

// Optionally, enable or disable writing compiled source to disk
scriptEngine.setWriteCompile(true);

// Create a JuneScript object for a specific script
JuneScript script = new JuneScript("exampleScript.java", "path/to/scripts");

// Compile the script
scriptEngine.compile(script);

// Load the compiled script as a ScriptableComponent
ScriptableComponent component = scriptEngine.loadScript(script);

// Execute the loaded component
component.execute();
