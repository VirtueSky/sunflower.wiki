### Dependence
- Use Newtonsoft.Json to serialize data (version < 2.4.5)
- Starting from version 2.4.6, the data system changes, switch to using [Unity.Serialization](https://docs.unity3d.com/Packages/com.unity.serialization@3.1/manual/index.html) to serialize binary data
### Note: Please consider carefully before updating to the new version (may cause loss of previous data)
### Use
- Load Data: `GameData.Load()` Load all data from file for game, data will be loaded automatically when starting the game
- Get Data: `GameData.Get("KEY", valueDefault);` use similar to PlayerPrefs
- Set Data: `GameData.Set("KEY", value);` use similar to PlayerPrefs
- Save Data: `GameData.Save()` data will be automatically saved when quit game or pause game.
- Has Key: `GameData.HasKey(string key)` to check if the profile has a key,
- DeleteKey: `GameData.DeleteKey(string key)`to delete the key from the profile
- DeleteAll: `GameData.DeleteAll()` to delete the entire key