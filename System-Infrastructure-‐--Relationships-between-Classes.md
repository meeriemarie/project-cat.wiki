## Overview
The game is built with modular, component-based architecture in Unity. Each gameplay system (player control, interaction, AI, scoring, UI, etc.) is represented through dedicated C# classes and MonoBehaviours. Below is the class design structure focusing on relationships, not detailed implementation.

---

## Class Relationship Diagram
```mermaid
classDiagram

class GameManager {
  +Handle game states
  +References PlayerController
  +References ScoreManager
  +References UIManager
}

class PlayerController {
  +Handle movement
  +Interact with InteractableObject
  +Trigger audio & animation
  +Inform ScoreManager
}

class CameraController {
  +Follow PlayerController
}

class ScoreManager {
  +Track points
  +Notify GameManager
}

class RoomManager {
  +Manage room layout
  +Trigger unlocks
}

class Room {
  +Room type
}

class ProceduralSpawner {
  +Spawn interactables per room type
}

class InteractableObject {
  +React to interaction
  +Assign points to ScoreManager
  +Play sound/animation
}

class ChaserBase {
  <<abstract>>
  +Patrol & detect
}

class HumanChaser {
  +Slow but smart
}

class DogChaser {
  +Fast, can dash
}

class AudioManager {
  +Play SFX & BGM
}

class UIManager {
  +Update HUD
}

GameManager --> ScoreManager
GameManager --> RoomManager

RoomManager --> Room
RoomManager --> ProceduralSpawner 

ChaserBase <|-- HumanChaser
ChaserBase <|-- DogChaser
```