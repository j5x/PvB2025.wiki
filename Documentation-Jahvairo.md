# ⚙️ Game Systems Overview
## This page documents the key systems recently implemented in the project. These systems form the foundation for core gameplay, visuals, and character interactions.

---

## 📱 UI Scaling System
### Purpose
* Ensures UI elements scale correctly across different mobile resolutions and aspect ratios.

### Features
* Uses Canvas Scaler set to Scale with Screen Size.
* Target resolution: 1080x1920 (Portrait).
* Anchors and pivots are set carefully for adaptive layouts.
* Combined with SafeArea system for notch support (see below).

```csharp
// Canvas Scaler Settings Example
canvasScaler.uiScaleMode = CanvasScaler.ScaleMode.ScaleWithScreenSize;
canvasScaler.referenceResolution = new Vector2(1080, 1920);
canvasScaler.screenMatchMode = CanvasScaler.ScreenMatchMode.MatchWidthOrHeight;
canvasScaler.matchWidthOrHeight = 0.5f; // Balanced scaling
```

## 🧷 Safe Area Support
### Purpose
Ensures UI does not overlap with device-specific screen cutouts (e.g., notches, home bars).

### Features
* Implemented via a SafeAreaController MonoBehaviour.
* Dynamically adjusts RectTransforms to fit inside the platform-specific safe zone.
* Works on iOS and Android.

```csharp
// SafeAreaController.cs (Excerpt)
void ApplySafeArea()
{
    Rect safeArea = Screen.safeArea;
    Vector2 anchorMin = safeArea.position;
    Vector2 anchorMax = safeArea.position + safeArea.size;

    anchorMin.x /= Screen.width;
    anchorMin.y /= Screen.height;
    anchorMax.x /= Screen.width;
    anchorMax.y /= Screen.height;

    rectTransform.anchorMin = anchorMin;
    rectTransform.anchorMax = anchorMax;
}
```

## 🩸 HP Bar Integration
### Purpose
Display the health of Player and Enemy in the UI.

### Features
* Health bar graphics are assigned and updated through the LevelManager.
* Bars are linked to Character HealthComponent.
* Fully supports future expansion for multiple enemies or boss health bars.

```csharp
// HealthComponent.cs (Excerpt)
[SerializeField] private Image healthBarFill;

public void UpdateHealthUI()
{
    healthBarFill.fillAmount = currentHealth / maxHealth;
}
```

## 🏆 Victory / Defeat System
### Purpose
Manages end-of-round outcomes, either win or lose.

### Features
* Integrated into `GameManager`.
* Triggers when:
  * Player HP reaches 0 → Defeat
  * Enemy defeated and last round completed → Victory
  * Round timer expires → conditionally triggers Defeat

* Displays Win/Lose UI panels.
* Halts gameplay and disables input on end.

```csharp
// GameManager.cs (Excerpt)
public void CheckVictoryCondition()
{
    if (playerHealth <= 0)
    {
        TriggerDefeat();
    }
    else if (AllEnemiesDefeated() && currentRound == finalRound)
    {
        TriggerVictory();
    }
}

void TriggerDefeat()
{
    gameState = GameState.Defeat;
    defeatPanel.SetActive(true);
    DisableInput();
}

void TriggerVictory()
{
    gameState = GameState.Victory;
    victoryPanel.SetActive(true);
    DisableInput();
}
```

## 🧍 Character Prefabs (Player / Enemy)
### Purpose
Provides modular prefabs for spawning characters in the scene.

### Player Prefab
* Contains:

  * `Character component`

  * `HealthComponent`

  * `Animator` with combat states
 
  * `WeaponCollider` (enabled via animation events)

### Enemy Prefab
* Contains:

  * `Character` + `EnemyAIComponent`

  * `AttackComponent` referencing ScriptableObjects

  * `Animator` with 3+ randomizable attack animations

## 🥊 Attack System (Player + Enemy)
### Player Attacks
* Triggered by Match-3 input (handled elsewhere).

* Player character enters attack animation.

* `WeaponCollider` is enabled at the correct frame via Animation Event.

* Damage is applied if it collides with the enemy.

### Enemy Attacks
* Automatically triggered by `AttackComponent` every X seconds.

* Uses ScriptableObject list of attack data (name, animation, damage).

* Chooses randomly from available attacks.

* Plays animation and applies damage to Player.

## 🧠 Character Classes (Inheritance)
### Base Class: `Character`
* Shared logic for:

  * HealthComponent

  * Damage + hit reactions

  * Animator setup

  * Animation triggers

### Subclasses:
* `Player`

  * Controlled via Match-3.

  * Triggers attacks via tile matches.

* `Enemy`

  * AI-driven.

  * Executes timed attacks from list.

  * Uses EnemyAIComponent for behavior.
