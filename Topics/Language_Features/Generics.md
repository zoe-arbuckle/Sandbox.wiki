# C# Generics
## References
- Github Copilot
- [Generics in .NET - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/standard/generics)
- [Generic Constraints in C# - Geeks for Geeks](https://www.geeksforgeeks.org/csharp/generic-constraints-in-c-sharp/)

## Notes
Generics are classes, structures, interfaces, and methods that have placeholders (type parameters) for one or more of the types that they stores or use.
```csharp
public class SimpleGenericClass<T>
{
	public T Field
}

SimpleGenericClass<string> g = new SimpleGenericClass<string>();mark
```