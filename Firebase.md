# Setup

- Open tab `Firebase` in `Sunflower Control Panel`

![Screenshot 2024-02-28 152147](https://github.com/VirtueSky/sunflower/assets/102142404/d3f59bc0-fcba-48a2-bfd6-baa6b0bd14e7)

- Install `Firebase Remote Config`, `Firebase Analytic` and dependencies if needed
- Add scripting define symbols to use

# Remote Config

- Add `Firebase Remote Config Manager` Component where you want to fetch data from firebase remote config

![Screenshot 2024-02-28 150743](https://github.com/VirtueSky/sunflower/assets/102142404/343e75e2-eec9-46ff-9132-cdc8aa9ece27)

- `Key` : Parameter name (Key)
- `Type Remote Config Data` : includes `Int Data`, `Bool Data` and `String Data`
- `Value` : Create `Scriptable variable` has the corresponding type `Type Remote Config Data`

![Screenshot 2024-02-28 151327](https://github.com/VirtueSky/sunflower/assets/102142404/6eb63def-0f3a-4f68-b3e5-aa0864aa5663)

(Note: Scriptable variable will have an initial value, no set data, no save data, no raise event (only contains runtime value) )

- `Result Value` : Value after fetching data.

Now use remote config scriptable variables for necessary features.

# Log Event Analytic

- Create scriptable log event firebase

![Screenshot 2024-02-28 152556](https://github.com/VirtueSky/sunflower/assets/102142404/801ed6cf-c73c-4574-8b1b-71fcee98cfe1)

- Has scriptable log event no parameter and scriptable log event (1,2,3,4,5,6) parameter
- You need to fill in `Event Name` and `Parameter Name` (for scriptable log event has parameter)
- Log Event

```csharp

    public LogEventFirebaseNoParam logEventStartGame;
    public LogEventFirebaseOneParam logEventWinLevel;

    void StartGame()
    {
        logEventStartGame.TrackEvent();
    }

    void WinLevel(string levelName)
    {
        logEventWinLevel.TrackEvent(levelName);
    }

```
# Debug View (Android only)

- Supports run debug view with just one button and you don't need to run commands in the terminal. That's very wonderful
