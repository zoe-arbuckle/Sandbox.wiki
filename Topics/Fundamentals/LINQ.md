# LINQ
## References
- Github Copilot
- [Overview of LINQ - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/linq/)

## Notes
### LINQ Basics & Query Syntax
LINQ, or *Language-Integrated Query*, is a set of technologies integrating SQL-like query capabilities directly into C#.

Queries are written in a declarative way using either *query syntax* or *method syntax*.

**Query Syntax Example**
```csharp
// Create a data source
int[] ages = [7, 49, 10, 28, 93, 24];

// Define the query expression
IEnumerable<int> ageQuery = 
	from age in ages
	where age > 30
	select age;

// Execute the query
foreach (var i in ageQuery)
{
	Console.Write(i + " ");
}

// Output: 49 93
```

**Method Syntax Example**
```csharp
int[] ages = [7, 49, 10, 28, 93, 24];

// Define the query expression
IEnumerable<int> ageQuery = ages.Where(num => num > 30);

// Execute the query
foreach (var i in ageQuery)
{
    Console.Write(i + " ");
}

// Output: 49 93
```

#### Common Mistakes
- Using `foreach` to manually filter or transform when LINQ already does this
- Not understanding that LINQ queries are often lazy (execute when results are enumerated, not when declared)
- Mixing query and method syntax inconsistently

### Select & Transformation
`Select` transforms each element in a collection to a new form - creating a new type, a computed value, or a modified object instead of just filtering.

```csharp
List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

// Example 1: Double each number
var doubled = from num in numbers
              select num * 2;

Console.WriteLine("Doubled:");
foreach (var num in doubled)
    Console.WriteLine(num);  // Output: 2, 4, 6, 8, 10

// Example 2: Convert to strings with custom format
var asStrings = from num in numbers
                select $"Number: {num}";

Console.WriteLine("\nAs strings:");
foreach (var str in asStrings)
    Console.WriteLine(str);  // Output: Number: 1, Number: 2, etc.

// Example 3: Create anonymous objects
var transformed = from num in numbers
                  select new { Original = num, Squared = num * num };

Console.WriteLine("\nSquared:");
foreach (var obj in transformed)
    Console.WriteLine($"{obj.Original} squared = {obj.Squared}");
```

#### Common Mistakes
- Confusing `Select` (transformation) with `Where` (filtering)
- Forgetting that `Select` can change the data type of collection items
- Not realizing you can nest complex logic inside `Select`
- Using `Select` when you only need to access properties (ok in some scenarios)

### Combining Where & Select (Chaining)
`Where` and `Select` can be combined to filter data and then transform only the data that needs to be transformed.

```csharp
List<int> numbers = new List<int> { 5, 12, 3, 18, 7, 25, 9 };

// Example 1: Filter then transform (query syntax)
var result1 = from num in numbers
              where num > 10
              select num * 2;

Console.WriteLine("Numbers > 10, doubled:");
foreach (var num in result1)
    Console.WriteLine(num);  // Output: 24, 36, 50

// Example 2: Same thing in method syntax (more common for chaining)
var result2 = numbers.Where(n => n > 10).Select(n => n * 2);

Console.WriteLine("\nSame result, method syntax:");
foreach (var num in result2)
    Console.WriteLine(num);

// Example 3: Complex chaining with strings
List<string> words = new List<string> { "apple", "banana", "cat", "dog", "elephant" };

var longWordsUppercase = from word in words
                         where word.Length > 3
                         select word.ToUpper();

Console.WriteLine("\nWords with length > 3, uppercase:");
foreach (var word in longWordsUppercase)
    Console.WriteLine(word);  // Output: APPLE, BANANA, ELEPHANT
```

#### Common Mistakes
- Wrong order - it is more efficient to filter first, then transform
- Forgetting LINQ operations can be chained together
- Using nested loops instead of method chaining
- Forgetting each operation returns a new `IEnumerable`

# [Example Project]()