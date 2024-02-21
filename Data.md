### Dependence
- Use Newtonsoft.Json to serialize data
### Use
- You need to use the library `using VirtueSky.DataStorage;`
- Get Data: `GameData.Get("KEY", valueDefault);`
- Set Data: `GameData.Set("KEY", value);`
- Save Data: Data will be automatically saved when quit game or pause game. However, you can also save manually by calling `GameData.Save()`
- Clear Data: The data is encrypted and saved to the `data.dat` file in the `TempDataStorage` folder. If you want to delete data, you can call `GameData.DelDataInStorage()` to delete the data file.