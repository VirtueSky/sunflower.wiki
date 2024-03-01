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