# What
- Some components support
# Component

## `HandleAnimancerComponent`
- Play animation by `Animancer`

```csharp

void PlayAnim(ClipTransition clip, Action _endAnim = null, float _durationFade = .2f, FadeMode mode = default)

```
- `PauseClip`

```csharp

void PauseClip(ClipTransition clip)

```

- `PauseAll`

```csharp

void PauseAll()

```

- `StopClip`

```csharp

void StopClip(ClipTransition clip)

```
- `StopAll`

```csharp

void StopAll()

```
## `AnimatorSkeletonComponent`

- `Init` after use

```csharp

void Init()

```
- `Initialize`

```csharp

void Initialize(bool reload = false)

```
- `ChangeAnimationName`
```csharp
void ChangeAnimationName(string animationName)
```

- `FlipX` & `FlipY`
```csharp
void FlipX(bool isFlipX = false)
void FlipY(bool isFlipY = false)
```

