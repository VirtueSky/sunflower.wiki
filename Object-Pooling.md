## Use
#### Note: From version 2.7.7 remove scriptable pool.
Demo use from version 2.7.7
```csharp
    public GameObject objPrefab;
    public List<PoolData> listPreSpawn;
    private GameObject ins;

    /// <summary>
    /// Init Pool before use
    /// </summary>
    public void InitPool()
    {
        Pool.InitPool();
    }

    /// <summary>
    /// Pre Spawn game object
    /// </summary>
    private void PreSpawn()
    {
        foreach (var poolData in listPreSpawn)
        {
            poolData.PreSpawn();
        }
    }

    /// <summary>
    /// Spawn game object
    /// </summary>
    public void SpawnObj()
    {
        ins = Pool.Spawn(objPrefab);
        // or
        ins = objPrefab.Spawn();
    }

    /// <summary>
    /// DeSpawn game Object
    /// </summary>
    public void DeSpawnObj()
    {
        Pool.DeSpawn(ins);
        // or
        ins.DeSpawn();
    }

    /// <summary>
    /// DeSpawn all pool
    /// </summary>
    public void DeSpawnAll()
    {
        Pool.DeSpawnAll();
    }

    /// <summary>
    /// Destroy all game object pool
    /// </summary>
    public void DestroyAll()
    {
        Pool.DestroyAll();
    }
```

#### Previous versions used the same as below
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

### Or you can customize GameObject Pool according to the example below
```csharp
using UnityEngine;
using VirtueSky.ObjectPooling;

[CreateAssetMenu(menuName = "GameObjectPool/CurrencyPool", fileName = "currency_pool")]
public class CurrencyPool : GameObjectPool
{
}
```
- Create ScriptableObject CurrencyPool

![Screenshot 2024-02-22 171512](https://github.com/VirtueSky/sunflower/assets/102142404/25e4e8d0-c3e8-41a7-814a-dcea642e3c38)

- You need to drag the prefab into the GameObject Pool
- Use GameObject Pool
```csharp
public class Test : MonoBehaviour
{
    public CurrencyPool currencyPool;
    public Transform parent;
    private GameObject coin;

    private void Start()
    {
        currencyPool.PreSpawn();
    }

    void Spawn()
    {
        coin = currencyPool.Spawn(transform);
    }

    void DeSpawn()
    {
        currencyPool.DeSpawn(coin);
    }
}
```