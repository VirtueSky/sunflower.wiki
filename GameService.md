### What
- Game service is tools support sign in `With Apple Id` and `Google Play Game Service`

### Use

- Attach `GooglePlayGamesAuthentication` (for Android) and `AppleAuthentication` (for iOS) to scene

![Screenshot 2024-07-30 094349](https://github.com/user-attachments/assets/52a6b58a-bc13-4f1f-a269-9772b60b9ab8)

- Open tab `GameService` in `Unity-Common Control Panel` to install library and add define symbols

![Screenshot 2024-07-30 094416](https://github.com/user-attachments/assets/ae0a637d-4062-483c-9587-f292eb6f99d7)

- Demo script

```csharp
    public EventNoParam loginEvent;
    public StatusLoginVariable statusLoginVariable;
    public StringVariable serverCodeVariable;

    private void OnEnable()
    {
        statusLoginVariable.AddListener(OnStatusLoginChange);
    }

    private void OnStatusLoginChange(StatusLogin obj)
    {
        switch (statusLoginVariable.Value)
        {
            case StatusLogin.Successful:
                Debug.Log("login successful");
                break;
            case StatusLogin.Failed:
                Debug.Log("login failed");
                break;
        }
    }

    [Button]
    public void Login()
    {
        loginEvent.Raise();
    }
```

- After calling `Login`, `statusLoginVariable` changes value
   - `Successful`: Login successful and `serverCodeVariable` has value
   - `Failed`: Login failed and `serverCodeVariable` is empty