# Functioneel ontwerp
**In je functional design beschrijf je hoe jullie product functioneel gaat werken. Naast beschrijvende teksten maak je bijvoorbeeld ook Activity Diagram(s), 1 page designs en eventueel sheets waarin duidelijk wordt hoe dingen moeten functioneren. Zorg dat je alles zodanig omschrijft dat iedereen die het lees kan begrijpen hoe de game werkt.**

## Game Flow Overview

### 1. Match-3 Phase (Preparation)

* The player has XX seconds to make matches.

* Matching tiles grants attack moves, energy, or buffs.

* Once the timer ends, the earned moves are locked in.

### 2. Fighting Phase (Execution)

* The player executes combos based on the acquired moves.

* The NPC enemy reacts with its own moves.

* The phase continues until one side’s health reaches 0.

### 3. Repeat the Cycle

* If the player wins → move to the next round.

* If the player loses → game over.


## Core Mechanics
### A. Match-3 System
* Grid: 8x8 (or customizable size).

* Tile Types:
     > Attack Tiles: Grants attack moves.

     > Energy Tiles: Charges special skills.

     > Buff Tiles: Increases attack/defense.

## Matching:

* 3-in-a-row: Small effect.

* 4-in-a-row: Medium effect.

* 5-in-a-row: Large effect or special skill unlock.

### B. Fighting System
* Player Actions:

    > Uses earned moves from Match-3 phase.

    > Can execute combos if conditions are met.

* Enemy AI:

    > Reacts based on a predefined attack pattern.

    > Has a defense phase to block or counter.
 