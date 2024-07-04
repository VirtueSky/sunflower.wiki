## What
- Touch handling support tool for unity games (use [Touch Phase](https://docs.unity3d.com/ScriptReference/TouchPhase.html))
## Use

- Attach `TouchInputManager` to the scene and click create `InputEvent`

![Unity_dDVXcpbXeX](https://github.com/VirtueSky/sunflower/assets/126542083/d228a464-bbd5-479d-8c4d-35b3523ee727)

- Demo script uses `TouchInputManager` (move gameobject cube by touch or mouse)

```csharp
    [SerializeField] private InputEventTouchBegin touchBeginEvent;
    [SerializeField] private InputEventTouchMove touchMoveEvent;
    [SerializeField] private InputEventTouchEnd touchEndEvent;
    [SerializeField] private InputEventTouchStationary touchStationary;
    [SerializeField] private InputEventTouchCancel touchCancel;

    public InputEventMouseDown onMouseDownEvent;
    public InputEventMouseUpdate onMouseUpdateEvent;
    public InputEventMouseUp onMouseUpEvent;
    public GameObject cube;
    public Camera camera;

    private void OnEnable()
    {
        touchBeginEvent.AddListener(StartTouch);
        touchMoveEvent.AddListener(MoveTouch);
        touchEndEvent.AddListener(EndTouch);
        touchStationary.AddListener(StationTouch);
        touchCancel.AddListener(CancelTouch);

        onMouseDownEvent.AddListener(MouseDown);
        onMouseUpdateEvent.AddListener(MouseUpdate);
        onMouseUpEvent.AddListener(MouseUp);
    }

    #region Touch

    private void StartTouch(Touch touch)
    {
        Debug.Log($"start: {touch.position}");
    }

    private void MoveTouch(Touch touch)
    {
        Debug.Log($"move: {touch.position}");
        cube.transform.SetPositionXY(camera.ScreenToWorldPoint(touch.position));
    }

    private void EndTouch(Touch touch)
    {
        Debug.Log($"end: {touch.position}");
    }

    private void StationTouch(Touch touch)
    {
        Debug.Log($"station: {touch.position}");
    }

    private void CancelTouch(Touch touch)
    {
        Debug.Log($"cancel: {touch.position}");
    }

    #endregion

    #region Mouse

    private void MouseDown(Vector3 v3)
    {
        Debug.Log($"mouse down: {v3}");
    }

    private void MouseUpdate(Vector3 v3)
    {
        Debug.Log($"mouse update: {v3}");
        cube.transform.SetPositionXY(camera.ScreenToWorldPoint(v3));
    }

    private void MouseUp(Vector3 v3)
    {
        Debug.Log($"mouse up: {v3}");
    }

    #endregion
```