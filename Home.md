```
PyGameEngine/
├── game_1/                     # Example game
│   ├── datas/                  # Game entities & world objects
│   │   ├── tiles.py            # Tile rendering & map logic
│   │   └── tiles.json          # Tile definitions & level data
│   │
│   ├── items/                  # Game entities & world objects
│   │   ├── character.py        # Player character logic
│   │   ├── enemy_1.py          # Enemy behavior & AI
│   │   ├── streetLight.py      # Environment / static objects
│   │   ├── info.py             # Item rendering
│   │   └── info.json           # Item metadata & configuration
│   │
│   └── images/                 # Global game assets
│
├── game_engine/                # Core game engine package
│   ├── core/                   # Core engine systems used during game runtime
│   │   ├── animation.py        # Animation system for sprites and entities
│   │   ├── camera.py           # Camera system controlling view, offsets and transformations
│   │   ├── light.py            # Lighting system with real-time shadows and light masking
│   │   ├── physic.py           # Physics system handling collisions and movement logic
│   │   └── ui.py               # UI system for in-game and editor interfaces
│   │
│   ├── items/                  # Game entities & world objects
│   │   └── template.py         # Base template for new game items
│   │
│   ├── ui/                     # UI & gameplay flow layer
│   │   ├── images/             # UI-related assets
│   │   ├── designer.py         # UI layout & scene composition
│   │   ├── game.py             # Core gameplay state & loop control
│   │   └── home.py             # Home / menu screen logic  
│   │
│   ├── main.py                 # Project entry point
│   ├── package.py              # Engine motors initializer
│   ├── event.py                # Centralized event handling
│   ├── game_state.py           # Global variable holder
│   └── news.txt                # Engine notes / dev logs
│
├── README.md                   # Project documentation
├── requirements.txt            # Python dependencies
├── LICENSE                     # MIT License
```

# Architectural Overview

This document describes the internal architecture of **PyGameEngine**, focusing on how responsibilities are separated across engine layers and how different components interact during runtime.

PyGameEngine is designed as a **modular, layered game engine**, prioritizing clarity, reusability, and performance in real-time applications.

---

## High-Level Architecture

The engine is organized into four main layers:

1. **Engine Core**
2. **Gameplay & Entities**
3. **UI & Game Flow**
4. **Data & Configuration**

Each layer has a clearly defined responsibility and communicates with others through well-defined boundaries.

---

## 1. Engine Core Layer

**Location:**  
```
game_engine/gameMotors.py
```

### Responsibilities
- Runs the main game loop
- Controls frame timing and tick rate
- Propagates update and render cycles
- Handles physics and movement updates

### Design Notes
- Independent from gameplay rules
- Does not contain UI or entity-specific logic
- Acts as the “motor” of the engine

---

## 2. Gameplay & Entity Layer

**Location:**  
```
game_engine/items/
```

### Responsibilities
- Defines all in-game objects (player, enemies, environment)
- Encapsulates object behavior and state
- Interacts with the engine via shared update methods

### Key Files
- `character.py` – Player logic
- `enemy_1.py` – Enemy AI and behavior
- `streetLight.py` – Static environment objects
- `template.py` – Base template for reusable entities
- `info.json` – Metadata and configuration

---

## 3. UI & Game Flow Layer

**Location:**  
```
game_engine/ui/
```

### Responsibilities
- Scene management (home, game, pause)
- Centralized event handling
- Tile-based rendering
- UI layout and composition

### Key Files
- `main.py` – Engine entry point
- `game.py` – Active gameplay state
- `home.py` – Menu / home screen
- `event.py` – Input and event abstraction
- `designer.py` – UI layout logic
- `tiles.py` – Tile rendering
- `tiles.json` – Map and tile data

---

## 4. Data & Configuration Layer

**Files:**
```
tiles.json
info.json
```

### Responsibilities
- Stores configuration and level data
- Enables data-driven behavior
- Reduces hardcoded logic

---

## Runtime Flow

1. `ui/main.py` initializes the engine  
2. Engine core starts the main loop  
3. Events are captured and processed  
4. Game entities update their state  
5. Physics and movement are applied  
6. Rendering is executed  
7. Loop continues until exit  

---

## Design Principles

- **Separation of Concerns**
- **Modularity**
- **Reusability**
- **Object-Oriented Architecture**
- **Performance Awareness**

---

## Summary

PyGameEngine’s architecture is intentionally simple but scalable.  
By isolating engine mechanics, gameplay logic, and UI flow, it provides a clean foundation for building and extending real-time Python games using PyGame.
