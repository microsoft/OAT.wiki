The OAT Analyzer has 4 Custom Delegate extensibility points and each built in operator also has a delegate that can be overridden.  These allow you to extend the functionality of the Analyzer to your own custom operations and arbitrary complex objects.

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

## Custom Operation
The Custom Operation Delegate allows you to extend Logical Analyzer with your own custom operation or operations.  Custom operations are also provided with the set of captures of previously evaluated clauses in the same rule.

To create a custom Operation you will extend the `OatOperation` class.  For example, lets make an operation that always returns true.

### OatOperation Constructor
In the constructor we specify that this is a Custom operation by providing `Operation.Custom` to the base constructor.  

We also specify the `CustomOperation` label.  You must use this label in your `Clause` to trigger the Operation.
```csharp
public ReturnTrueOperation(Analyzer analyzer) : base(Operation.Custom, analyzer)
{
    CustomOperation = "ReturnTrue";
    OperationDelegate = NoOperationOperationDelegate;
    ValidationDelegate = NoOperationValidationDelegate;
}
```

### Operation Delegate
This simple delegate just returns true.
```csharp
internal OperationResult ReturnTrueOperationOperationDelegate(Clause clause, object? state1, object? state2, IEnumerable<ClauseCapture>? captures)
{
    return new OperationResult(true);
}
```

### Validation Delegate
This delegate warns if you have provided extra data this operation doesn't need when specifying your Clause.
```csharp
internal IEnumerable<Violation> ReturnTrueOperationValidationDelegate(Rule rule, Clause clause)
{
    if (clause.Data?.Any() || clause.DictData?.Any()){
        yield return new Violation("No Data is expected.", rule, clause);
    }
}
```

### Final Product

```csharp
public class ReturnTrueOperation : OatOperation
{
    public ReturnTrueOperation(Analyzer analyzer) : base(Operation.Custom, analyzer)
    {
        CustomOperation = "ReturnTrue";
        OperationDelegate = NoOperationOperationDelegate;
        ValidationDelegate = NoOperationValidationDelegate;
    }

    internal OperationResult ReturnTrueOperationOperationDelegate(Clause clause, object? state1, object? state2, IEnumerable<ClauseCapture>? captures)
    {
        return new OperationResult(true);
    }

    internal IEnumerable<Violation> ReturnTrueOperationValidationDelegate(Rule rule, Clause clause)
    {
        if (clause.Data?.Any() || clause.DictData?.Any()){
            yield return new Violation("No Data is expected.", rule, clause);
    }
}
```

## Overriding Built-In Operations

You can also override the built-in operations. 

To override the built-in Operator you want to modify just set the OatOperation object appropriately and call SetOperation as normal.

```csharp
var analyzer = new Analyzer();
analyzer.SetOperation(YourCustomOperation);
```