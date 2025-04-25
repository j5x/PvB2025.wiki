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

  * `Character` : 'Player.cs'

  * `HealthComponent.cs`

  * `AttackComponent.cs` with AI-control disabled
 
  * `Animator` with combat transitions

### Enemy Prefab
* Contains:

  * `Character` : `Enemy.cs`

  * `AttackComponent.cs` - with an array of attacks

  * `Animator` with 3+ randomizable attack animations

## 🥊 Attack System (Player + Enemy)

### AttackComponent
- Holds a list of `AttackConfig` ScriptableObjects.
- Plays the associated animation (`animator.SetTrigger()`).
- After a configurable delay, applies damage directly to the opposing character.
- ✅ No hitboxes or colliders needed — targets are found via `FindObjectOfType<>()`.

```csharp
// AttackComponent.cs (Excerpt)
public void PerformAttack(int? attackIndex = null)
{
    currentAttackConfig = attackConfigs[attackIndex ?? Random.Range(0, attackConfigs.Count)];
    animator.SetTrigger(currentAttackConfig.animatorParameter);
    Invoke(nameof(ExecuteAttackLogic), currentAttackConfig.attackDelay);
}

private void ExecuteAttackLogic()
{
    if (character is Player)
        FindObjectOfType<Enemy>()?.TakeDamage(currentAttackConfig.attackDamage);
    else if (character is Enemy)
        FindObjectOfType<Player>()?.TakeDamage(currentAttackConfig.attackDamage);
}
```

## 🧑‍🎮 Player Attacks
- Triggered by Match-3 input (`GridManager.OnMatchMade`).
- Has a short cooldown (`attackCooldown`) to prevent rapid spamming.
- Damage is applied automatically — no physical collision checks required.

```csharp
// Player.cs (Excerpt)
protected override void Attack()
{
    if (isAttacking || attackComponent == null || attackComponent.attackConfigs.Count == 0)
        return;

    isAttacking = true;
    attackComponent.PerformAttack(0);
    StartCoroutine(ResetAttackCooldown());
}
```
## 👹 Enemy (Inherits from Character)

### 🔧 Initialization
- Retrieves (or adds) `AttackComponent` in `Awake()`.
- Sets default attack via `InitializeAttack()`.
- Starts timed AI attack loop using `AIControlledAttackLoop(interval)`.

### 🕒 Auto-Attacks
- Attacks repeatedly using `InvokeRepeating()` every `attackInterval` seconds.
- Chooses a random attack from the list each time.

### 💀 On Death
- Notifies `RoundTimer` directly via `NotifyEnemyDefeated()`.
- Allows `GameManager` to track round progression.

```csharp
// AttackComponent.cs (Excerpt)
public void AIControlledAttackLoop(float interval)
{
    if (!isAIControlled) return;
    InvokeRepeating(nameof(PerformRandomAttack), 0f, interval);
}
```


## 🧠 Character Classes (Inheritance)
### Base Class: `Character`
* Shared logic for:
  * HealthComponent
  * AttackComponent
  * Damage + hit reactions

  * Animator setup

  * Animation triggers

```csharp
// Character.cs (Excerpt)
public virtual void TakeDamage(float damage)
{
    if (healthComponent != null)
        healthComponent.TakeDamage((int)damage);
}
```

### Subclasses:
* `Player`

  * Controlled via Match-3.

  * Triggers attacks via tile matches.

* `Enemy`

  * AI-driven.

  * Executes timed attacks from list.

  * Uses EnemyAIComponent for behavior.
