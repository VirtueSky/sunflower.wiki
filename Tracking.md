## Firebase Tracking
- Create scriptable log event firebase

![Screenshot 2024-02-28 152556](https://github.com/VirtueSky/sunflower/assets/102142404/801ed6cf-c73c-4574-8b1b-71fcee98cfe1)

- Has scriptable log event no parameter and scriptable log event (1,2,3,4,5,6) parameter
- You need to fill in `Event Name` and `Parameter Name` (for scriptable log event has parameter)
- Log Event

```csharp

    public TrackingFirebaseNoParam logEventStartGame;
    public TrackingFirebaseOneParam logEventWinLevel;

    void StartGame()
    {
        logEventStartGame.TrackEvent();
    }

    void WinLevel(string levelName)
    {
        logEventWinLevel.TrackEvent(levelName);
    }

```
## Adjust Tracking
## AppsFlyer Tracking