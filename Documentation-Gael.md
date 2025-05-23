# Unity Game Mechanic Documentation

## 1. Loading Screen System
### 1.1. Overview
A self-contained scene and manager that asynchronously loads any target scene while updating a UI progress bar and optional percentage text. It enforces a minimum display time so the bar never snaps instantly to 100%.

***

### 1.2. GameLoader Utility
A tiny static helper for passing “which scene to load next” into the LoadingScene.

```csharp
public static class GameLoader
{
    /// <summary>
    /// Assign this before loading the LoadingScene.
    /// </summary>
    public static string NextSceneName;
}
```

***

### 1.3. LoadingScreenManager
#### Responsibilities

* Read GameLoader.NextSceneName on Start().

* Kick off an AsyncOperation for that scene.

* Update a Slider (progressBar) and TextMeshProUGUI (progressText) each frame.

* Enforce a minimum load-screen duration (minLoadTime) even if the target scene loads faster.

* Activate the new scene once both loading and the delay have completed.

```csharp
public class LoadingScreenManager : MonoBehaviour
{
    [Header("UI References")]
    [SerializeField] private Slider progressBar;
    [SerializeField] private TextMeshProUGUI progressText;

    [Header("Timing")]
    [Tooltip("Minimum seconds to show the bar filling to 100%")]
    [SerializeField] private float minLoadTime = 2f;

    private void Start() {
        string scene = GameLoader.NextSceneName;
        if (string.IsNullOrEmpty(scene)) {
            Debug.LogError("NextSceneName not set!");
            return;
        }
        StartCoroutine(LoadWithMinimumTime(scene));
    }

    private IEnumerator LoadWithMinimumTime(string targetScene) {
        var op = SceneManager.LoadSceneAsync(targetScene);
        op.allowSceneActivation = false;
        float start = Time.time;

        while (true) {
            float raw = Mathf.Clamp01(op.progress / 0.9f);
            float timed = Mathf.Clamp01((Time.time - start) / minLoadTime);
            float display = Mathf.Min(raw, timed);

            progressBar.value    = display;
            progressText.text    = $"{Mathf.RoundToInt(display * 100f)}%";

            if (op.progress >= 0.9f && Time.time - start >= minLoadTime) {
                op.allowSceneActivation = true;
                yield break;
            }
            yield return null;
        }
    }
}
```

### 1.4. Inspector Setup
1. GameLoader

* No Inspector component; just call

```csharp
GameLoader.NextSceneName = "YourGameplayScene";
SceneManager.LoadScene("LoadingScene");
```
### 1.5. LoadingScreenManager (placed in LoadingScene)

* Progress Bar → assign your UI Slider.

* Progress Text → assign any TextMeshProUGUI (optional).

* Min Load Time → tweak how long the bar takes to fill.


***

## 2. Round-Timer & Enemy Spawner
### 2.1. Overview
A simple “three-round” timer that counts down, spawns up to N enemies per round, advances rounds on enemy death, and triggers game-over if time expires first.

### 2.2. RoundTimer
#### Responsibilities

* Hold an array of round durations (float[] roundDurations = {45, 45, 60}).

* Expose two UnityEvents:

* OnRoundStart(int roundNumber) → UI can update “Round X” displays.

* OnGameOver() → UI can show game-over screen.

* Count down in a coroutine.

* Watch a flag isEnemyDead (set externally) to advance to the next round.

```csharp
public class RoundTimer : MonoBehaviour
{
    public UnityEvent<int> OnRoundStart;
    public UnityEvent       OnGameOver;
    [SerializeField] private TMP_Text timerText;

    private float[] roundDurations = {45f, 45f, 60f};
    private int    currentRound;
    private float  timeRemaining;
    private bool   isTimerRunning;
    private bool   isEnemyDead;

    private void Start() => StartRound(0);

    private void StartRound(int idx) {
        if (idx >= roundDurations.Length) {
            Debug.Log("All rounds complete!");
            return;
        }
        currentRound = idx;
        timeRemaining = roundDurations[idx];
        isTimerRunning = true;
        isEnemyDead = false;

        OnRoundStart.Invoke(idx + 1);
        UpdateTimerUI();
        StartCoroutine(TimerCoroutine());
    }

    private IEnumerator TimerCoroutine() {
        while (isTimerRunning && timeRemaining > 0) {
            yield return new WaitForSeconds(1f);
            timeRemaining--;
            UpdateTimerUI();
            if (isEnemyDead) {
                StartNextRound();
                yield break;
            }
        }
        if (timeRemaining <= 0f) OnGameOver.Invoke();
    }

    private void StartNextRound() {
        isTimerRunning = false;
        StartRound(currentRound + 1);
    }

    private void UpdateTimerUI() {
        if (timerText) timerText.text = $"Time: {timeRemaining}s";
    }

    /// <summary>
    /// Call this from Enemy’s OnDeath to signal the round is won.
    /// </summary>
    public void EnemyDefeated() => isEnemyDead = true;
}
```

### 2.3. EnemySpawner
#### Responsibilities

* Spawn up to maxSpawns instances of a given enemyPrefab, each after respawnDelay seconds.

* Assigns itself (spawner) into the new Enemy so the Enemy can notify it on death.

```csharp
public class EnemySpawner : MonoBehaviour
{
    [SerializeField] private GameObject enemyPrefab;
    [SerializeField] private Transform  spawnPoint;
    [SerializeField] private float      respawnDelay = 2f;
    [SerializeField] private int        maxSpawns = 3;

    private int spawnCount;
    private GameObject currentEnemy;

    private void Start() => SpawnEnemy();

    public void SpawnEnemy() {
        if (spawnCount >= maxSpawns) return;
        StartCoroutine(SpawnWithDelay());
    }

    private IEnumerator SpawnWithDelay() {
        yield return new WaitForSeconds(respawnDelay);
        currentEnemy = Instantiate(enemyPrefab, spawnPoint.position, spawnPoint.rotation);
        var e = currentEnemy.GetComponent<Enemy>();
        if (e != null) e.spawner = this;
        spawnCount++;
    }
}
```

### 2.4. Wiring Them Together
#### 1. RoundTimer in your scene:

* Hook its OnRoundStart(int) → update your “Round X” UI.

* Hook its OnGameOver() → show game-over screen or return to menu.

#### 2. EnemySpawner placed somewhere in the scene:

* Set Enemy Prefab, Spawn Point, Respawn Delay, Max Spawns.

#### 3. Enemy script (derived from Character) calls both:

* On its HealthComponent.OnDeath, call both:

```csharp
spawner?.SpawnEnemy();
FindObjectOfType<RoundTimer>()?.EnemyDefeated();
```
* This signals the RoundTimer that the current enemy died, advancing the round, and tells the spawner to spawn the next.

### 2.5. Per-Round Stat Boosts & Victory
* When OnRoundStart(roundIndex) fires, you can:

* Increase the player’s stats (e.g. healthComponent.ApplyHealthBuff(50, 0)).

* Or adjust the next enemy’s config (e.g. enemyPrefab.GetComponent<AttackComponent>().attackConfigs[0].attackDamage += 10).

* After the third round’s enemies spawn and die, StartRound(3) will “out of bounds” and simply log “All rounds complete!” — tie that to your victory UI or scene-transition call in OnRoundStart or via another UnityEvent.


***



## 3. Health Configuration (HealthConfig)
### 3.1. Overview
* ScriptableObject that defines per-character health parameters:

  * `maxHealth`

  * `canRegenerate`

  * `regenRate` & `regenAmount`

Each character (player or enemy) points at one of these configs so you can tweak HP and regen in the Inspector.


### 3.2. HealthComponent
#### * MonoBehaviour you add (or auto-add) to every character.

* Fields

  * baseMaxHealth, currentHealth

  * regenMultiplier, damageMultiplier

#### * Initialization

  * InitializeHealth(HealthConfig) reads the SO into baseMaxHealth & currentHealth.

  * Starts a repeating regen coroutine if enabled.

#### * Public API

  * TakeDamage(int amount) → applies multipliers, clamps at 0, fires OnHealthChanged(int) and OnDeath when HP hits zero.

  * Heal(int amount) → clamps at max, fires OnHealthChanged.

#### * Events

  * OnHealthChanged(int) → subscribe UI bars or other feedback.

  * OnDeath → triggers character cleanup or round logic.

### 3.3. Character Base Class
#### *  Abstract Character : MonoBehaviour that both Player and Enemy inherit.

#### * Responsibility

  * In Awake() it ensures there’s a HealthComponent, runs InitializeHealth, and hooks OnDeath → Die().

  * Exposes public virtual void TakeDamage(float) which simply calls the HealthComponent.
 
  * Defines two abstract methods Attack() and Defend() for subclasses to implement.

### 3.4. AttackComponent
#### * MonoBehaviour you attach alongside Character.

#### * Config

  * A list of AttackConfig ScriptableObjects, each defining an animation trigger, damage amount, and delay.

  * A flag isAIControlled to auto-loop attacks on enemies.

#### * PerformAttack

  * Chooses an AttackConfig, fires the Animator trigger, and uses Invoke(ExecuteAttackLogic, delay) to schedule the hit.

#### * ExecuteAttackLogic

  * Looks at character (Player or Enemy) and finds the opposing actor in the scene (FindObjectOfType<Enemy>() or <Player>()).

  * Calls that actor’s TakeDamage(attackDamage).

  * Logs the hit.

### 3.5. Runtime Flow
1. Match-3 trigger (or a button press) calls Player.Attack(), which under the hood does attackComponent.PerformAttack().

2. The Animator plays the punch/kick animation.

3. After attackDelay seconds, ExecuteAttackLogic() runs and applies damage to the target’s HealthComponent.

4. HealthComponent.TakeDamage() reduces HP, fires OnHealthChanged (UI updates), and if HP ≤ 0, fires OnDeath.

5. OnDeath in the Character base class calls Die(), which cleans up the GameObject (and informs the spawner or round timer).


# Special Attack System Documentation

This document outlines the architecture, components, and integration steps for the green-only special attack feature in the Match-3 game.

---

## Overview

When the player matches green tiles in the grid:

1. **GridManager** detects and clears matches.

2. It fires a **`OnColorMatched(string color, int count)`** event for every color, and a **`OnMatchMade()`** event for any match.

3. A **`GreenSpecialController`** listens to these events:

   * **`OnColorMatched`** → increments the **`SpecialBar`** only on green.
   * **`OnMatchMade`** → decides whether to perform a normal or special attack:

     * If the special bar is full, it fires the special attack via **`AttackComponent.PerformAttack(specialIndex)`**.
     * Otherwise, it fires the normal attack via **`AttackComponent.PerformAttack()`**.

4. **`AttackComponent`** executes the chosen `AttackConfig`, triggering animations and applying damage.

---

## Components

### 1. GridManager

* **Responsibilities**: Spawn tiles, detect matches, clear matched tiles, fire events.
* **Key Fields**:

  * `public event Action OnMatchMade;`
  * `public event Action<string,int> OnColorMatched;`
* **Integration Points**:

  ```csharp
  // Inside ClearMatches loop:
  OnColorMatched?.Invoke(color, count);
  OnMatchMade?.Invoke();
  ```

### 2. SpecialBar

* **Responsibilities**: Track green "candy" points, display UI, reset on full.
* **Public API**:

  ```csharp
  void AddCandy(int amount);
  bool ConsumeFullBar();
  ```
* **Behavior**:

  * `AddCandy` clamps currentCandy between 0 and maxCandy and updates the Slider.
  * `ConsumeFullBar` returns true once when the bar hits max, then resets to zero.

### 3. GreenSpecialController

* **Responsibilities**: Orchestrate candy collection, UI filling, and conditional attack dispatch.
* **Subscriptions**:

  ```csharp
  gridManager.OnColorMatched += HandleColorMatch;
  gridManager.OnMatchMade    += HandleAnyMatch;
  ```
* **Logic**:

  ```csharp
  void HandleColorMatch(string color, int count)
  {
      if (color == "Green")
          specialBar.AddCandy(count * candyPerTile);
  }

  void HandleAnyMatch()
  {
      if (specialBar.ConsumeFullBar())
          attackComponent.PerformAttack(specialIndex); // special
      else
          attackComponent.PerformAttack();             // normal
  }
  ```

### 4. AttackComponent

* **Responsibilities**: Execute an `AttackConfig`: trigger animator, log, invoke damage after delay.
* **Public API**:

  ```csharp
  void PerformAttack(int? attackIndex = null);
  ```
* **Internal Flow**:

  ```csharp
  int idx = attackIndex ?? Random.Range(...);
  currentConfig = attackConfigs[idx];
  animator.SetTrigger(currentConfig.animatorParameter);
  Invoke(nameof(ExecuteAttackLogic), currentConfig.attackDelay);
  ```

---

## Setup Instructions

1. **GridManager**

   * Place the `GridManager` prefab into your Match-3 scene.
   * Ensure your tile prefabs are tagged exactly: `"Green"`, `"Red"`, `"Blue"`, etc.

2. **Player Prefab**

   * Add the `GreenSpecialController` component to your Player.
   * Add or ensure `AttackComponent` and `SpecialBar` references:

     * Leave `gridManager` blank → it will auto-find on scene load.
     * `specialBar` → drag your UI Slider GameObject.
     * `specialIndex` → index of *your* special `AttackConfig` in the `attackConfigs` list.

3. **SpecialBar UI**

   * Create a UI Slider.
   * Attach the `SpecialBar` script.
   * Configure `maxCandy` (e.g., 10).

4. **AttackConfig SOs**

   * Create ScriptableObjects under **Enemies/AttackConfig**.
   * Fill `attackName`, `attackDamage`, `attackDelay`, `animatorParameter`.

5. **Scene Loading**

   * Player persists across scenes (e.g., from Selection to Match-3).
   * `GreenSpecialController` uses `SceneManager.sceneLoaded` to subscribe when `GridManager` appears.

---

## Debugging Tips

* **Subscription Logs**: In `GreenSpecialController`, log inside `TrySubscribe()` and your handlers.
* **Event Firing Logs**: In `GridManager.ClearMatches`, log before `OnColorMatched` and `OnMatchMade`.
* **Instance IDs**: Log `GetInstanceID()` to verify you subscribe to the correct `GridManager` instance.
* **Tile Tag**: Check that your green prefab’s **Tag** field is exactly `"Green"`.

---

With these components wired together, you’ll have a modular, event-driven special attack that only triggers on green matches and cancels the normal attack when the special bar is full.

<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 3 []"><span>🎵 BackgroundMusicManager Documentation</span></h2><p><span><strong>Description:</strong></span><span>
The </span><code><span>BackgroundMusicManager</span></code><span> is responsible for loading, playing, and managing background music in Candy Dandy. This class ensures seamless transitions between music tracks, maintains volume settings, and responds to game events (such as pausing, resuming, or changing game scenes).</span></p><h3><span>Core Functionality</span></h3><ul data-spread="false"><li><p><span><strong>Singleton Pattern:</strong></span><span> Guarantees a single centralized instance that consistently manages music playback.</span></p></li><li><p><span><strong>Track Loading:</strong></span><span> Asynchronously loads audio clips from the </span><code><span>Resources</span></code><span> folder or via asset bundles.</span></p></li><li><p><span><strong>Transitions:</strong></span><span> Supports crossfading between two tracks with configurable fade duration.</span></p></li><li><p><span><strong>Volume Control:</strong></span><span> Tracks current volume settings and applies changes in real time (including mute/unmute).</span></p></li><li><p><span><strong>Event Handling:</strong></span><span> Listens for game events to pause, resume, or switch tracks at level transitions.</span></p></li></ul><h3><span>Public Method Overview</span></h3>
Method | Description
-- | --
void PlayMusic(string trackName) | Plays the specified track. If another track is already playing, it crossfades to the new one.
void StopMusic(float fadeDuration = 1f) | Stops the current track using a fade-out over fadeDuration seconds.
void SetVolume(float volume) | Sets the music volume (0.0 – 1.0) and applies it immediately.
void Mute(bool mute) | Mutes or unmutes the music.
void OnLevelChanged(int newLevelIndex) | Automatically loads and plays the appropriate track for the new level.

<h3><span>Usage Example</span></h3><pre><code><span>// Start background music at game launch
BackgroundMusicManager.Instance.PlayMusic("MainTheme");

// Mute music when opening the pause menu
BackgroundMusicManager.Instance.Mute(true);

// Unmute with fade-in effect
BackgroundMusicManager.Instance.Mute(false);

// Switch to boss battle theme during a level change
BackgroundMusicManager.Instance.PlayMusic("BossTheme");</span></code></pre><h3><span>Implementation Details</span></h3><ul data-spread="false"><li><p><span><strong>AudioSource Pool:</strong></span><span> Maintains one or more </span><code><span>AudioSource</span></code><span> components on the </span><code><span>MusicPlayer</span></code><span> GameObject for handling crossfades.</span></p></li><li><p><span><strong>Fade Coroutine:</strong></span><span> Uses coroutines to smoothly interpolate volume during fade-in and fade-out operations.</span></p></li><li><p><span><strong>Configuration:</strong></span><span> Supports configurable default settings (fade duration, default track) via a </span><code><span>ScriptableObject</span></code><span>.</span></p></li></ul><h3><span>Extension Possibilities</span></h3><ul data-spread="false"><li><p><span>Adaptive music support: Dynamically adjust music based on gameplay intensity.</span></p></li><li><p><span>Integration with audio mixer groups: Apply real-time effects like reverb or low-pass filters.</span></p></li><li><p><span>Track preloading: Preload upcoming tracks to minimize loading delays during scene transitions.</span></p></li></ul><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3 data-pm-slice="1 3 []"><span>⚔️ SpecialAttackManager Documentation</span></h3><p><span><strong>Description:</strong></span><span>
The </span><code><span>SpecialAttackManager</span></code><span> orchestrates special abilities for characters in Candy Dandy. It handles registration, execution, visual/audio effects, damage calculation, and cooldown management to ensure balanced and responsive gameplay.</span></p><h4><span>Core Functionality</span></h4><ul data-spread="false"><li><p><span><strong>Initialization:</strong></span><span> Registers each character’s special attack parameters (damage, range, cooldown, effect prefab) at game startup.</span></p></li><li><p><span><strong>Execution Trigger:</strong></span><span> Listens for player input or AI triggers to initiate a special attack sequence.</span></p></li><li><p><span><strong>VFX &amp; SFX Playback:</strong></span><span> Spawns particle systems, animates effects, and plays associated sound clips when an attack is executed.</span></p></li><li><p><span><strong>Damage Resolution:</strong></span><span> Determines targets in range, applies damage based on character stats and resistances, and notifies health systems.</span></p></li><li><p><span><strong>Cooldown Management:</strong></span><span> Starts and tracks cooldown timers to prevent repeated use, firing events when cooldowns begin or end.</span></p></li></ul><h4><span>Public Method Overview</span></h4>
Method | Description
-- | --
void RegisterAttack(string characterId, AttackConfig config) | Registers a special attack configuration for a character.
void ExecuteAttack(string characterId, Vector3 position) | Executes the special attack at the given position, if off cooldown.
bool IsOnCooldown(string characterId) | Returns true if the specified character’s special attack is still cooling down.
float GetCooldownRemaining(string characterId) | Returns the remaining cooldown time in seconds.
event Action<string, bool> OnCooldownChanged | Event invoked when a character’s cooldown status changes (true = cooldown started, false = ended).

<h4><span>Usage Example</span></h4><pre><code><span>// Define attack configuration
AttackConfig fireballConfig = new AttackConfig {
    damage       = 50,
    range        = 5f,
    cooldown     = 10f,
    effectPrefab = fireballPrefab
};
// Register the attack
SpecialAttackManager.Instance.RegisterAttack("LollyGirl", fireballConfig);

// When player presses the special attack button:
if (!SpecialAttackManager.Instance.IsOnCooldown("LollyGirl")) {
    Vector3 targetPos = GetAttackTargetPosition();
    SpecialAttackManager.Instance.ExecuteAttack("LollyGirl", targetPos);
}</span></code></pre><h4><span>Implementation Details</span></h4><ul data-spread="false"><li><p><span><strong>AttackConfig Struct:</strong></span><span> Encapsulates damage, range, cooldown duration, and effect prefab.</span></p></li><li><p><span><strong>Coroutine CooldownRoutine:</strong></span><span> Manages per-character cooldowns with yield-based timing.</span></p></li><li><p><span><strong>Object Pooling:</strong></span><span> Reuses instantiated VFX prefabs for performance efficiency.</span></p></li><li><p><span><strong>Event-Driven UI:</strong></span><span> UI buttons or overlays subscribe to </span><code><span>OnCooldownChanged</span></code><span> to reflect availability.</span></p></li></ul><h4><span>Extension Opportunities</span></h4><ul data-spread="false"><li><p><span><strong>Composite Attacks:</strong></span><span> Support chaining multiple effects in one special move.</span></p></li><li><p><span><strong>Upgrade Scaling:</strong></span><span> Adjust damage or cooldown based on player progression or item buffs.</span></p></li><li><p><span><strong>Advanced Audio Mixing:</strong></span><span> Integrate with audio mixer snapshots for dynamic attack soundscapes.</span></p></li></ul><!--EndFragment-->
</body>
</html>

