### Dependence
- Use Newtonsoft.Json to serialize data (version < 2.4.5)
- Starting from version 2.4.6, the data system changes, switch to using [Unity.Serialization](https://docs.unity3d.com/Packages/com.unity.serialization@3.1/manual/index.html) to serialize binary data
### Note: Please consider carefully before updating to the new version (may cause loss of previous data)
### Use
- Load Data: `GameData.Load()` Load all data from file for game, this function will be called automatically when starting the game
- Get Data: `GameData.Get("KEY", valueDefault);`
- Set Data: `GameData.Set("KEY", value);`
- Save Data: Data will be automatically saved when quit game or pause game. However, you can also save manually by calling `GameData.Save()`
- Clear Data: The data is encrypted and saved to the `data.dat` file in the `TempDataStorage` folder. If you want to delete data, you can call `GameData.DelDataInStorage()` to delete the data file.