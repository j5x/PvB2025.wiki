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
* Responsibilities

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