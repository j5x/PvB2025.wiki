# ⚙️ Game Systems Overview

## This page documents the key systems recently implemented in the project. These systems form the foundation for core gameplay, visuals, and character interactions.

---

## 📱 UI Scaling System

### Purpose

Ensures UI elements scale correctly across different mobile resolutions and aspect ratios.

### Features

* Canvas Scaler set to Scale with Screen Size.
* Target resolution: 1080x1920 (Portrait).
* Anchors and pivots carefully configured.
* Combined with SafeArea system for notch support.

```csharp
canvasScaler.uiScaleMode = CanvasScaler.ScaleMode.ScaleWithScreenSize;
canvasScaler.referenceResolution = new Vector2(1080, 1920);
canvasScaler.screenMatchMode = CanvasScaler.ScreenMatchMode.MatchWidthOrHeight;
canvasScaler.matchWidthOrHeight = 0.5f; // Balanced scaling
```

---

## 🧷 Safe Area Support

### Purpose

Prevents UI overlap with notches/home bars.

### Features

* `SafeAreaController` dynamically adjusts `RectTransform` anchors.

```csharp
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

---

## 🩸 HP Bar Integration

### Purpose

Displays Player and Enemy health in the UI.

### Features

* Bars are linked to `HealthComponent`.
* Updates via `LevelManager`.

```csharp
[SerializeField] private Image healthBarFill;

public void UpdateHealthUI()
{
    healthBarFill.fillAmount = currentHealth / maxHealth;
}
```

---

## 🏆 Victory / Defeat System

### Purpose

Manages round-end win/lose states.

### Features

* Integrated in `GameManager`.
* Triggers via HP or round status.
* Locks input and displays result UI.

```csharp
public void CheckVictoryCondition()
{
    if (playerHealth <= 0)
        TriggerDefeat();
    else if (AllEnemiesDefeated() && currentRound == finalRound)
        TriggerVictory();
}

void TriggerDefeat() { /* ... */ }
void TriggerVictory() { /* ... */ }
```

---

## 🧍 Character Prefabs (Player / Enemy)

### Modular Prefab Design

#### Player Prefab

* `Character.cs`
* `HealthComponent.cs`
* `AttackComponent.cs` (AI disabled)
* `Animator` (combat transitions)

#### Enemy Prefab

* `Enemy.cs`
* `AttackComponent.cs` (random attacks)
* `Animator` (multiple animations)

---

## 🥊 Attack System (Player + Enemy)

### AttackComponent

* Uses `AttackConfig` ScriptableObjects.
* Animations via `SetTrigger()`.
* Delayed damage to opposing character.

```csharp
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
    else
        FindObjectOfType<Player>()?.TakeDamage(currentAttackConfig.attackDamage);
}
```

---

## 💥 VFX System (Visual Feedback for Attacks)

### Purpose

Adds animated visual feedback using VFX prefabs.

### Features

* `VfxComponent` added to characters.
* AttackConfig updated with VFX Prefab reference.
* Instantiates VFX prefab when attack triggers.

```csharp
// VfxComponent.cs (Excerpt)
public void PlayVFX(GameObject vfxPrefab, Vector3 position)
{
    if (vfxPrefab != null)
        Instantiate(vfxPrefab, position, Quaternion.identity);
}
```

```csharp
// AttackConfig.cs includes:
public GameObject vfxPrefab;
```

```csharp
// In AttackComponent.cs
vfxComponent.PlayVFX(currentAttackConfig.vfxPrefab, transform.position);
```

---

## 🧑‍🎮 Player Attacks

* Triggered by Match-3 input.
* Cooldown prevents spam.

```csharp
protected override void Attack()
{
    if (isAttacking || attackComponent == null || attackComponent.attackConfigs.Count == 0)
        return;

    isAttacking = true;
    attackComponent.PerformAttack(0);
    StartCoroutine(ResetAttackCooldown());
}
```

---

## 👹 Enemy System

### Initialization

* Grabs AttackComponent in `Awake()`.
* Starts AI attack loop.

### Auto-Attacks

* Uses `InvokeRepeating()` every interval.
* Randomly selects attack each cycle.

### Death

* Notifies `RoundTimer`.

```csharp
public void AIControlledAttackLoop(float interval)
{
    if (!isAIControlled) return;
    InvokeRepeating(nameof(PerformRandomAttack), 0f, interval);
}
```

---

## 🧠 Character Class Inheritance

### Base Class: `Character`

```csharp
public class Character : MonoBehaviour
{
    protected HealthComponent healthComponent;
    protected AttackComponent attackComponent;
    protected VfxComponent vfxComponent;

    public virtual void TakeDamage(float damage)
    {
        if (healthComponent != null)
            healthComponent.TakeDamage((int)damage);
    }
}
```

### Subclasses

* `Player`: Match-3 controlled.
* `Enemy`: AI-driven via timed attack system.

```mermaid
classDiagram
    Character <|-- Player
    Character <|-- Enemy
    class Character {
        -HealthComponent healthComponent
        -AttackComponent attackComponent
        -VfxComponent vfxComponent
        +TakeDamage(float)
    }
    class Player
    class Enemy
```

---
