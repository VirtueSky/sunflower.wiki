After inheriting from [BaseMono](https://github.com/VirtueSky/sunflower/blob/main/VirtueSky/Core/BaseMono.cs)
- `Tick` Same `Update`
- `LateTick` Same `LateUpdate`
- `FixedTick` Same `FixedUpdate`
- `DoEnable` Same `OnEnable`
- `DoDisable` Same `OnDisable`

All class that inherit from `BaseMono` when called `Tick` (`LateTick` or `FixedTick`) will be updated at only one [MonoGlobal](https://github.com/VirtueSky/sunflower/blob/main/VirtueSky/Global/MonoGlobal.cs) (inherited from `Monobehaviour`).
