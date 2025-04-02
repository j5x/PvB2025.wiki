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

### 2. Match-3 System

   * Handles tile spawning, matching, clearing, and falling mechanics.

   * Uses A pathfinding logic* for smooth tile dropping.

### Fighting System

   * Uses a turn-based combat system based on collected moves.

   * AI-controlled enemy with behavior trees.

### UI/UX System

Manages grid input, animations, and combat transitions.

  * A. Key Algorithms & Solutions
  * B. Match-3 Tile Matching Algorithm
### Grid Representation:

* Stored as a 2D array (GameObject[,] grid).

* Each tile has a position (x, y), type, and effect.

* Matching Logic (Horizontal & Vertical Scan)

* Iterate through the grid to detect three or more adjacent tiles.

* If a match is found, store the positions and clear tiles.

