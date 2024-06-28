## Common.Transform

- `ClearTransform` Clear all child game object of transform
```csharp
    // API
    static Transform ClearTransform(this Transform transform)
```
Example
```csharp
    public GameObject container;
    public void ClearContainer()
    {
        container.transform.ClearTransform();
        // or
        Common.ClearTransform(container.transform);
    }
```
- `ToWorldPosition` Convert UI position to world position

```csharp
    // API
    static Vector2 ToWorldPosition(this RectTransform transform, Camera camera = null)
```
Note: if camera is null, then camera is equal to main camera (`Camera.main`)

Example
```csharp
      public RectTransform rect;
      public Camera camera;
      
      Vector2 GetPos()
      {
          return rect.ToWorldPosition(camera);
          // or return Common.ToWorldPosition(rect, camera);
      }
```
- `SetPositionX` Set position x, y or z
```csharp
    // API
    static void SetPositionX(this Transform transform, float x)
    static void SetPositionY(this Transform transform, float y)
    static void SetPositionZ(this Transform transform, float z)
```
Example
```csharp
    public Transform trans;

    public void SetPositionX()
    {
        trans.SetPositionX(1.2f);
        // or
        Common.SetPositionX(trans, 1.2f);
    }
```

- `SetPositionXY` Set position x and y
```csharp
    // API
    static void SetPositionXY(this Transform transform, in Vector2 v2)
    static void SetPositionXY(this Transform transform, float x, float y)
    static void SetPositionXY(this Transform transform, Transform target)
```
- Similar to `SetPositionXY`, there is also `SetPositionYZ` and `SetPositionXZ`

Example
```csharp
        public Transform trans;
        public Vector2 v2;
        public Transform transTarget;

        public void SetPositionXY()
        {
            trans.SetPositionXY(1.2f, 3.1f);
            trans.SetPositionXY(v2);
            trans.SetPositionXY(transTarget);
        }
```
- `SetRelativePositionX` Add an amount to the x coordinate (Similar api for y and z coordinates)
```csharp
    // API
    static void SetRelativePositionX(this Transform transform, float x)
    static void SetRelativePositionY(this Transform transform, float y)
    static void SetRelativePositionZ(this Transform transform, float z)
```
Example
```csharp
        public Transform trans;

        /// <summary>
        /// Suppose: trans.position.x: 1
        /// After SetRelativePositionX: 1 + 1.2f = 2.2f
        /// </summary>
        public void SetPosition()
        {
            trans.SetRelativePositionX(1.2f);
        }
```

- `SetRelativePositionXY` Add an amount to the x and y coordinate
```csharp
    // API
    static void SetRelativePositionXY(this Transform transform, in Vector2 v2)
    static void SetRelativePositionXY(this Transform transform, float x, float y)
    static void SetRelativePositionXY(this Transform transform, Transform target)
```
- Similar to `SetRelativePositionXY`, there is also `SetRelativePositionXZ` and `SetRelativePositionYZ`

Example
```csharp
        public Transform trans;
        public Vector2 v2;
        public Transform transTarget;

        public void SetPosition()
        {
            trans.SetRelativePositionXY(1.2f, 3.1f);
            trans.SetRelativePositionXY(v2);
            trans.SetRelativePositionXY(transTarget);
        }
```

- `SetLocalPositionX` Set local position x , y or z coordinate
```csharp
    // API
    static void SetLocalPositionX(this Transform transform, float x)
    static void SetLocalPositionY(this Transform transform, float y)
    static void SetLocalPositionZ(this Transform transform, float z)
```
Example
```csharp
        public Transform trans;

        public void SetPosition()
        {
            trans.SetLocalPositionX(1.2f);
            // or
            Common.SetLocalPositionX(trans, 1.2f)
        }
```

- `SetLocalPositionXY`, `SetLocalPositionXZ`, `SetLocalPositionYZ` Set local position for x and y coordinate
```csharp
    // API
    static void SetLocalPositionXY(this Transform transform, in Vector2 v2)
    static void SetLocalPositionXY(this Transform transform, float x, float y)
    static void SetLocalPositionXY(this Transform transform, Transform target)

    static void SetLocalPositionXZ(this Transform transform, in Vector2 v2)
    static void SetLocalPositionXZ(this Transform transform, float x, float z)
    static void SetLocalPositionXZ(this Transform transform, Transform target)
    
    static void SetLocalPositionYZ(this Transform transform, in Vector2 v2)
    static void SetLocalPositionYZ(this Transform transform, float y, float z)
    static void SetLocalPositionYZ(this Transform transform, Transform target)
```

- `SetRelativeLocalPositionX`, `SetRelativeLocalPositionY`, `SetRelativeLocalPositionZ` Add an amount to the x, y or z local coordinate
```csharp
    //API
    static void SetRelativeLocalPositionX(this Transform transform, float x)
    static void SetRelativeLocalPositionY(this Transform transform, float y)
    static void SetRelativeLocalPositionZ(this Transform transform, float z)
```
- `SetRelativeLocalPositionXY` Add an amount to x and y local coordinate
- Similar to `SetRelativeLocalPositionXY`, there is also `SetRelativeLocalPositionXZ` and `SetRelativeLocalPositionYZ`
```csharp
    // API
    static void SetRelativeLocalPositionXY(this Transform transform, in Vector2 v2)
    static void SetRelativeLocalPositionXY(this Transform transform, float x, float y)
    static void SetRelativeLocalPositionXY(this Transform transform, Transform target)
    
    static void SetRelativeLocalPositionXZ(this Transform transform, in Vector2 v2)
    static void SetRelativeLocalPositionXZ(this Transform transform, float x, float z)
    static void SetRelativeLocalPositionXZ(this Transform transform, Transform target)
    
    static void SetRelativeLocalPositionYZ(this Transform transform, in Vector2 v2)
    static void SetRelativeLocalPositionYZ(this Transform transform, float y, float z)
    static void SetRelativeLocalPositionYZ(this Transform transform, Transform target)
```
- `SetScaleX` Set scale x, y or z
```csharp
    // API
    static void SetScaleX(this Transform transform, float x)
    static void SetScaleY(this Transform transform, float y)
    static void SetScaleZ(this Transform transform, float z)
```

- `SetScaleXY`, `SetScaleXZ`, `SetScaleYZ` Set scale x and y, x and z, y and z

```csharp
    // API
    static void SetScaleXY(this Transform transform, in Vector2 v2)
    static void SetScaleXY(this Transform transform, float x, float y)
    static void SetScaleXY(this Transform transform, float value) // scale x and y are the same value
    static void SetScaleXY(this Transform transform, Transform target)
    
    static void SetScaleXZ(this Transform transform, in Vector2 v2)
    static void SetScaleXZ(this Transform transform, float x, float z)
    static void SetScaleXZ(this Transform transform, float value)
    static void SetScaleXZ(this Transform transform, Transform target)
    
    static void SetScaleYZ(this Transform transform, in Vector2 v2)
    static void SetScaleYZ(this Transform transform, float y, float z)
    static void SetScaleYZ(this Transform transform, float value)
    static void SetScaleYZ(this Transform transform, Transform target)
```

- `SetScale` Set scale x, y and z are the name value

```csharp
    // API
    static void SetScale(this Transform transform, float value)
```
- `SetRelativeScaleX`, `SetRelativeScaleY`, `SetRelativeScaleZ` Add an amount to x, y or z scale

```csharp
    // API
    static void SetRelativeScaleX(this Transform transform, float x)
    static void SetRelativeScaleY(this Transform transform, float y)
    static void SetRelativeScaleZ(this Transform transform, float z)
```


