### Use
- Create ScriptableObject Pools (Right-click on the folder in assets > `Create` > `ObjectPooling` > `Pools`)

![Screenshot 2023-10-10 at 23 08 09](https://github.com/VirtueSky/sunflower/assets/126542083/c414d912-ed44-417f-abc0-cbb99e09bf0d)

Or you can create `Pools` by (`Sunflower` on the windows bar > `Create Pools`)

![Screenshot 2023-10-10 at 23 13 25](https://github.com/VirtueSky/sunflower/assets/126542083/9b3e414b-d6fe-469e-9151-6bf50b3f19db)

- After create `Pools`, declare Pool in class and drag ScriptableObject Pools from asset to inspector to use.

![Screenshot 2023-10-10 at 23 25 31](https://github.com/VirtueSky/sunflower/assets/126542083/b7218bb7-d1f9-47db-8327-28846ef442cb)

- Demo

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