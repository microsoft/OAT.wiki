The Logical Analyzer has 4 Delegate extensibility points.  These allow you to extend the functionality of Logical Analyzer to your own custom operations and arbitrary complex objects.


## Property Parsing
The property parsing delegate provides a way to parse object types that Logical Analyzer doesn't support natively.  For example, parsing Dictionaries and Lists that are not string based.

```csharp
public delegate (bool Processed, object? Result) PropertyExtractionDelegate(object? obj, string index);
```

As an example, in [Attack Surface Analyzer](https://github.com/microsoft/AttackSurfaceAnalyzer/) we extend Logical Analyzer property parsing to support our usage of TpmAlgId in dictionaries. [link](https://github.com/microsoft/AttackSurfaceAnalyzer/blob/ed94a33f6b3c9884bda995e1e03c5ac533e3f559/Lib/Utils/AsaAnalyzer.cs#L23)
```csharp
public static (bool, object?) ParseCustomAsaProperties(object? obj, string index)
{
    switch (obj)
    {
        case Dictionary<(TpmAlgId, uint), byte[]> algDict:
            var elements = Convert.ToString(index, CultureInfo.InvariantCulture)?
                .Trim('(').Trim(')').Split(new[] { ',' }, StringSplitOptions.RemoveEmptyEntries);
            if (Enum.TryParse(typeof(TpmAlgId), elements.First(), out object? result) &&
                result is TpmAlgId Algorithm && uint.TryParse(elements.Last(), out uint Index) &&
                algDict.TryGetValue((Algorithm, Index), out byte[]? byteArray))
            {
                return (true, byteArray);
            }
            else
            {
                return (true, null);
            }
    }
    return (false, null);
}
```

### Value Extraction
The value extraction property provides an extension mechanism to provide a way to turn an object into extracted strings for Logical Analyzer to compare.

```csharp
public delegate (bool Processed, 
    IEnumerable<string> valsExtracted, 
    IEnumerable<KeyValuePair<string, string>> dictExtracted)
        ObjectToValuesDelegate(object? obj);

```

In [Attack Surface Analyzer](https://github.com/microsoft/AttackSurfaceAnalyzer/) we also extend Value extraction to support our usage of TpmAlgId in dictionaries. [link](https://github.com/microsoft/AttackSurfaceAnalyzer/blob/ed94a33f6b3c9884bda995e1e03c5ac533e3f559/Lib/Utils/AsaAnalyzer.cs#L43)
```csharp
public static (bool Processed, 
    IEnumerable<string> valsExtracted, 
    IEnumerable<KeyValuePair<string, string>> dictExtracted) 
        ParseCustomAsaObjectValues(object? obj)
{
    if (obj is Dictionary<(TpmAlgId, uint), byte[]> algDict)
    {
        return (true,Array.Empty<string>(), algDict.ToList()
            .Select(x => 
                new KeyValuePair<string, string>(x.Key.ToString(), Convert.ToBase64String(x.Value)))
                    .ToList());
    }
    return (false, Array.Empty<string>(), Array.Empty<KeyValuePair<string,string>>());
}
```

### Custom Operation
The Custom Operation Delegate allows you to extend Logical Analyzer with your own custom operation or operations.

```csharp
public delegate (bool Applies, bool Result) OperationDelegate(Clause clause, 
    IEnumerable<string>? valsToCheck, IEnumerable<KeyValuePair<string, string>> dictToCheck, 
    object? before, object? after);

```

In the [tests](https://github.com/microsoft/LogicalAnalyzer/blob/dc3ecb3928e73eee10f354d9a22425e1c0eee7f4/LogicalAnalyzer.Tests/ExpressionsTests.cs#L611) we test extending with a custom Operation 
```csharp
var analyzer = new Analyzer();

analyzer.CustomOperationDelegates.Add((clause, listValues, dictionaryValues, before, after) =>
{
    if (clause.Operation == OPERATION.CUSTOM)
    {
        if (clause.CustomOperation == "RETURN_TRUE")
        {
            return true;
        }
    }
    return false;
});
```

### Rule Validation
If you want to perform extra validation on your rules (for example after adding a custom operation) you can also extend the rule verification process with your own delegate.

```csharp
public delegate (bool Applies, IEnumerable<Violation> Violations) ValidationDelegate(Rule r, Clause c);
```

The [tests](https://github.com/microsoft/LogicalAnalyzer/blob/df5407784ff2c39bc79bb0d1dc03b760c97598a1/LogicalAnalyzer.Tests/ExpressionsTests.cs#L903) contain this example of adding a validation delegate.
```csharp
analyzer.CustomOperationValidationDelegates.Add(parseFooOperations);

(bool Applies, IEnumerable<Violation> Violations) parseFooOperations(Rule r, Clause c)
{
    switch (c.CustomOperation)
    {
        case "FOO":
            if (!c.Data.Any())
            {
                return (true, new Violation[] {new Violation("FOO Operation expects data", r, c)});
            }
            break;
        default:
            return (false, Array.Empty<Violation>());
            break;
    }
};
```