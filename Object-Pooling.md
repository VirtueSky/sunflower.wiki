# Use
### Create ScriptableObject Pools (Open tab Pools Sunflower Control Panel)

![Pools](https://github.com/VirtueSky/sunflower/assets/56286032/bb2ab375-1b0a-4837-b0d8-faec02994c34)

### After create `Pools`, declare Pool in class and drag ScriptableObject Pools from asset to inspector to use.

![Screenshot 2023-10-10 at 23 25 31](https://github.com/VirtueSky/sunflower/assets/126542083/b7218bb7-d1f9-47db-8327-28846ef442cb)

### Demo

```csharp
using UnityEngine;
using VirtueSky.ObjectPooling;

public class TestPools : MonoBehaviour
{
    public Pools pools;
    public GameObject coinPrefab;

    private void Start()
    {
        pools.Initialize();
    }

    public void SpawnCoin()
    {
        pools.Spawn(coinPrefab);
    }

    public void DeSpawnCoinPrefab()
    {
        pools.Despawn(coinPrefab);
    }
}
```