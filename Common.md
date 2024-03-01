## Common
- `IsInteger` checks the input value is an integer or not
```csharp
static bool IsInteger(float value)
```
- `GetNumberInAString` Gets the first number that appears in the input string
```csharp
static int GetNumberInAString(string str)
// exp: str = ab234dc => result: 234
// exp: str = ab23df45 => result: 23
```
- `CallActionAndClean` execute the call action and remove the original reference
```csharp
static void CallActionAndClean(ref Action action)
```
- `IsNullOrEmpty` check null or empty
```csharp
static bool IsNullOrEmpty<T>(this List<T> source) // check list
static bool IsNullOrEmpty<T>(this T[] source) // check array
static bool IsNullOrEmpty<TKey, TValue>(this Dictionary<TKey, TValue> source) // check dictionary
```