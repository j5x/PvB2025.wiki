# Technisch Ontwerp
**Je technisch design bestaat uit beschrijvende teksten en ondersteunende images, schetsen of (UML)diagrammen waarmee je de verschillende technische oplossingen uitlegt. Denk aan hoe je bijvoorbeeld zorgt dat je online multiplayer kunt spelen. Of welke wiskundige oplossing of algoritmes je gaat gebruiken voor complexe mechanics. Denk ook aan een releaseplan voor de klant (Hoe moet de klant straks de game uitrollen?)**


# Technical Design for Match-3 Fighting Game
### This document outlines the technical implementation of the game, including algorithms, data structures, and system architecture.

# Architecture Overview
## Main Systems
The game is built on Unity (C#) with a component-based structure:

### 1. Game Manager

   * Controls the main game loop.

   * Switches between Match-3 phase and Fighting phase.

```mermaid
flowchart TD
    A[Start Game] --> B[Match-3 Phase]
    B --> C{All moves collected?}
    C -->|No| B
    C -->|Yes| D[Fighting Phase]
    D --> E{Enemy defeated?}
    E -->|No| D
    E -->|Yes| F[Check Rounds]
    F -->|More rounds| B
    F -->|Last round done| G[End Game]
```

### 2. Match-3 System

   * Handles tile spawning, matching, clearing, and falling mechanics.

   * Uses A pathfinding logic* for smooth tile dropping.

```mermaid
flowchart TD
  A[Start Game] --> B[Match-3 Phase]
  B --> C{All moves collected?}
  C -->|No| B
  C -->|Yes| D[Fighting Phase]
  D --> E{Enemy defeated?}
  E -->|No| D
  E -->|Yes| F[Check Rounds]
  F -->|More rounds| B
  F -->|Last round| G[End Game]
```


### Fighting System

   * Uses a turn-based combat system based on collected moves.

   * AI-controlled enemy with behavior trees.
   * Array of attacks instead of list since attacks are predefined.

```mermaid
graph LR
  subgraph Fighting
    PCHAR[Player]
    ECHAR[Enemy]
    ATTC[AttackComponent]
    TMGR[TurnManager]
    BTREE[BehaviorTree]
  end

  PCHAR --> ATTC
  ECHAR --> ATTC
  TMGR --> ATTC
  BTREE --> TMGR
  PCHAR --> TMGR

```

### UI/UX System

Manages grid input, animations, and combat transitions.

  * A. Key Algorithms & Solutions
  * B. Match-3 Tile Matching Algorithm

```mermaid
graph LR
  subgraph Match-3
    GMGR[GridManager]
    TSPN[TileSpawner]
    MDTC[MatchDetector]
    TCLR[TileClearer]
    GRTL[GravityApplier]
  end

  GMGR --> TSPN
  TSPN --> MDTC
  MDTC --> TCLR
  TCLR --> GRTL
  GRTL --> GMGR
```


### Grid Representation:

* Stored as a 2D array (GameObject[,] grid).

* Each tile has a position (x, y), type, and effect.

* Matching Logic (Horizontal & Vertical Scan)

* Iterate through the grid to detect three or more adjacent tiles.

* If a match is found, store the positions and clear tiles.
```mermaid
flowchart TD
  A[Start Detection]
  B[For each cell]
  C{Horizontal run ≥ 3?}
  D{Vertical run ≥ 3?}
  E[Mark matched tiles]
  F[Clear marked tiles]
  G[Apply gravity]
  H[Refill empty cells]
  I[Done]

  A --> B
  B --> C
  C -->|Yes| E
  C -->|No| D
  D -->|Yes| E
  D -->|No| B
  E --> B
  B -->|all done| F --> G --> H --> I
```