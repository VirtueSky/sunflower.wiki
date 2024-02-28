# Remote Config

- Add `Firebase Remote Config Manager` Component where you want to fetch data from firebase remote config

![Screenshot 2024-02-28 150743](https://github.com/VirtueSky/sunflower/assets/102142404/343e75e2-eec9-46ff-9132-cdc8aa9ece27)

- `Key` : Parameter name (Key)
- `Type Remote Config Data` : includes `Int Data`, `Bool Data` and `String Data`
- `Value` : Create Scriptable variable has the corresponding type `Type Remote Config Data`

![Screenshot 2024-02-28 151327](https://github.com/VirtueSky/sunflower/assets/102142404/6eb63def-0f3a-4f68-b3e5-aa0864aa5663)

(Note: Scriptable variable will have an initial value, no set data, no save data, no raise event (only contains runtime value) )

- `Result Value` : Value after fetching data.

Now use remote config scriptable variables for necessary features.

# Log Event Analytic