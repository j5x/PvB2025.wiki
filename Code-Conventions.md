## 1. Project Structure:
* 📂 Scripts/ ->
* 📂 Core/ → (GameManager, SceneLoader, Services)
* 📂 Gameplay/ → (Match3, Fighting, Player, Enemy, AI)
* 📂 UI/ → (HUD, Menus, Popups)
* 📂 Data/ → (ScriptableObjects, JSON, Configurations)

## 2. Naming Conventions:
* ✅ C# Files & Classes → PascalCase (GameManager.cs, Match3Grid.cs)
* ✅ Methods → PascalCase (HandleMatch(), SpawnComboEffect())
* ✅ Variables → camelCase (currentHealth, maxComboCount)
* ✅ Constants → UPPER_CASE (MAX_LIVES, MATCH3_TILE_SIZE)
* ✅ Enums → PascalCase (GameState.Idle, TileType.Gem)
* ✅ Interfaces → Prefix with I (IGridGenerator, IPlayerInput)
* ✅ ScriptableObjects → SO_ Prefix (SO_GameConfig, SO_PlayerData)

## 3. General Structure:
* Public Fields (Serialized optional )
* Private Fields
* Unity Methods
* Custom Methods (Functions)

## 4. Data Management
* ScriptableObjects for Data Management
* Object Pooling for Performance (Re-useable Tiles & UI)

## 5. Mobile Optimization
* Avoid Garbage Collection spikes
* Sprite Atlases
* Batch Similar Game Objects