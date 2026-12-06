# VR Interaction Prototype

A small VR scene for the Meta Quest 2 with my own grab system, teleporting between two places, and a few interactive objects. I made it for the Introduction to XR Systems course at the University of Oulu (spring 2026).


## Features

- **Custom grabbing** – grab any object tagged `Grabbable` with either hand. The object follows both the position and the rotation of your hand, so it turns around your hand naturally instead of snapping to it.
- **Passing between hands** – if one hand is holding something, the other hand can take it over.
- **Double rotation mode** – optional setting that doubles the object's rotation compared to your hand, so you can turn things further with less wrist movement.
- **Teleport inside / outside** – a button jumps the player between an inside and an outside location.
- **Light switch** – a button turns the room light red.
- **Orbiting moon** – a moon that rotates continuously in the scene.
- **Quit button** – closes the app (or stops Play mode in the editor).

## Built with

- Unity
- C#
- Unity Input System (controller buttons are mapped with `InputActionReference`)
- Meta Quest 2

## Scripts

| Script | What it does |
| --- | --- |
| `CustomGrab.cs` | Grabbing, hand-to-hand passing and the double rotation option |
| `BreakOut.cs` | Teleports the player between the inside and outside locations |
| `LightSwitch.cs` | Changes the light colour to red on button press |
| `OrbitMoon.cs` | Rotates the moon at a set speed |
| `QuitGame.cs` | Quits the app on button press |

## How to run

1. Clone the repo and open the project in Unity [version].
2. Connect a Quest 2 with Quest Link, or switch the build target to Android to install it on the headset.
3. Open the scene `Assets/Scenes/[SceneName].unity` and press Play.
