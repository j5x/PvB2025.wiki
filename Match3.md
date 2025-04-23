# 🧩 Grid Offset Documentation for Match-3 Game

## 🎯 Goal
Allow the **Match-3 grid** to be manually positioned in the Unity Inspector using a `gridOffset` field, **without it being overwritten at runtime**.

---

## ✅ Final Setup

### Grid Offset Variable

```csharp
[SerializeField] private Vector3 gridOffset;
```

> This lets you position the grid wherever you want in the scene from the Unity Inspector.

---

## 📦 Updated Functions

### `SpawnTile`

```csharp
private void SpawnTile(int x, int y)
{
    GameObject tilePrefab;
    do
    {
        tilePrefab = GetRandomTilePrefab();
    } while (WouldCreateMatch(x, y, tilePrefab));

    Vector3 spawnPosition = new Vector3(x * tileSize, y * tileSize, 0) + gridOffset;

    GameObject tile = Instantiate(tilePrefab, spawnPosition, Quaternion.identity, transform);
    
    Tile tileComponent = tile.GetComponent<Tile>();
    tileComponent.SetGridPosition(new Vector2Int(x, y));

    _grid[x, y] = tile;
}
```

### `MoveTile`

```csharp
private IEnumerator MoveTile(Tile tile, Vector3 targetPos)
{
    if (tile == null || tile.gameObject == null) yield break;

    float duration = 0.2f;
    float elapsedTime = 0f;
    Vector3 startPos = tile.transform.position;

    while (elapsedTime < duration)
    {
        if (tile == null || tile.gameObject == null) yield break;

        tile.transform.position = Vector3.Lerp(startPos, targetPos + gridOffset, elapsedTime / duration);
        elapsedTime += Time.deltaTime;
        yield return null;
    }

    if (tile != null && tile.gameObject != null)
    {
        tile.transform.position = targetPos + gridOffset;
    }
}
```

---

## ❗ Common Issue: `gridOffset` Resets to `(-2, -2, 0)`

### Cause
This usually happens if the script has something like:

```csharp
gridOffset = new Vector3(-width / 2f * tileSize, -height / 2f * tileSize, 0);
```

> **This overrides** any manual values you’ve set in the Inspector.

---

## ✅ Fix

1. **Remove any runtime assignment** of `gridOffset`.
2. Make sure `gridOffset` is **only marked with `[SerializeField]`**.
3. Set the offset manually in the Unity Inspector.
4. Optionally, protect the runtime assignment:

```csharp
private void Start()
{
    if (gridOffset == Vector3.zero)
    {
        gridOffset = new Vector3(-width / 2f * tileSize, -height / 2f * tileSize, 0);
    }

    _grid = new GameObject[width, height];
    GenerateGrid();
}
```

---

## 🎮 Usage Example

To center the grid on screen:
- Set `gridOffset` to `(-width/2 * tileSize, -height/2 * tileSize, 0)` manually in the Inspector.

To pin it to the top-left:
- Set `gridOffset` to `(0, screenHeight - gridHeight, 0)` (customized to your camera setup).
