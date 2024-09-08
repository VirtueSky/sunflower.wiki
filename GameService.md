### What
- Game service is tools support sign in `With Apple Id` and `Google Play Game Service`

### Use

- Attach `GooglePlayGamesAuthentication` (for Android) and `AppleAuthentication` (for iOS) to scene

![Screenshot 2024-07-30 094349](https://github.com/user-attachments/assets/52a6b58a-bc13-4f1f-a269-9772b60b9ab8)

- Open tab `GameService` in `Magic Panel` to install library and add define symbols

<img width="915" alt="Screenshot 2024-09-08 at 21 02 44" src="https://github.com/user-attachments/assets/e29002b4-4893-4860-b5e2-f72a2befdebf">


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