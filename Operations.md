Operations are defined in the [OPERATION](https://github.com/microsoft/OAT/blob/main/OAT/Operation.cs) enum.

All Operations have access to some data:
* `valsToCheck` The strings extracted from Properties, Fields or Lists.
* `dictToCheck` The strings extracted from Dictionaries.
* `state1` The first object state provided.
* `state2` The second object state provided.

In addition, many operations take argument data either in the form of a `List<string>` called `Data` or a `List<KeyValuePair<string,string>>` called `DictData`.

## REGEX
Performs regular expression matching using the provided Data.
### Takes
`Data` - `List<strings>` of Regular Expressions to match
### Returns
`true` when any of the Regexes in Data match any of the `valsToCheck` values extracted from the Field 

### Example
From https://github.com/microsoft/OAT/blob/4b35986ca31058694035a4f77694070da3091957/OAT.Tests/OperationsTests.cs#L871-L895
```csharp
[TestMethod]
public void VerifyRegexOperator()
{
    var falseRegexObject = "TestPathHere";
    var trueRegexObject = "Directory/File";

    var regexRule = new Rule("Regex Rule")
    {
        Clauses = new List<Clause>()
        {
            new Clause(OPERATION.REGEX)
            {
                Data = new List<string>()
                {
                    ".+\\/.+"
                }
            }
        }
    };

    var regexAnalyzer = new Analyzer();
    var ruleList = new List<Rule>() { regexRule }; ;

    Assert.IsTrue(regexAnalyzer.Analyze(ruleList, trueRegexObject).Any());
    Assert.IsFalse(regexAnalyzer.Analyze(ruleList, falseRegexObject).Any());
}
```

## EQ
Simple equals operation.
### Takes
`Data` - `List<string>` to check equality
### Returns
`true` when any of the strings in `Data` are in `valsToCheck`
### Example
https://github.com/microsoft/OAT/blob/4b35986ca31058694035a4f77694070da3091957/OAT.Tests/OperationsTests.cs#L455-L484
```csharp
public void VerifyEqOperator()
{
    var assertTrueObject = new TestObject()
    {
        StringField = "Magic",
        BoolField = true,
        IntField = 700
    };

    var assertFalseObject = new TestObject()
    {
        StringField = "NotMagic",
        BoolField = false,
        IntField = 701
    };

    var stringEquals = new Rule("String Equals Rule")
    {
        Target = "TestObject",
        Clauses = new List<Clause>()
        {
            new Clause(OPERATION.EQ, "StringField")
            {
                Data = new List<string>()
                {
                    "Magic"
                }
            }
        }
    };

    var analyzer = new Analyzer();
    var ruleList = new List<Rule>() { stringEquals };

    var trueObjectResults = analyzer.Analyze(ruleList, assertTrueObject);
    var falseObjectResults = analyzer.Analyze(ruleList, assertFalseObject);

    Assert.IsTrue(trueObjectResults.Any(x => x.Name == "Bool Equals Rule"));
    Assert.IsTrue(trueObjectResults.Any(x => x.Name == "Int Equals Rule"));
    Assert.IsTrue(trueObjectResults.Any(x => x.Name == "String Equals Rule"));

    Assert.IsFalse(falseObjectResults.Any(x => x.Name == "String Equals Rule"));
}
```

## NEQ
Simple Not equals operation.
### Takes
`Data` - `List<string>` to check equality

### Returns
`true` when none of the strings in `Data` are in `valsToCheck`

### Example
From https://github.com/microsoft/OAT/blob/4b35986ca31058694035a4f77694070da3091957/OAT.Tests/OperationsTests.cs#L532-L561
```csharp
public void VerifyNeqOperator()
{
    var assertFalseObject = new TestObject()
    {
        StringField = "Magic",
        BoolField = true,
        IntField = 700
    };

    var assertTrueObject = new TestObject()
    {
        StringField = "NotMagic",
        BoolField = false,
        IntField = 701
    };

    var intNotEquals = new Rule("Int Not Equals Rule")
    {
        Target = "TestObject",
        Clauses = new List<Clause>()
        {
            new Clause(OPERATION.NEQ, "IntField")
            {
                Data = new List<string>()
                {
                    "700"
                }
            }
        }
    };

    var analyzer = new Analyzer();
    var ruleList = new List<Rule>() { intNotEquals};

    var trueObjectResults = analyzer.Analyze(ruleList, assertTrueObject);
    var falseObjectResults = analyzer.Analyze(ruleList, assertFalseObject);

    Assert.IsTrue(trueObjectResults.Any(x => x == intNotEquals));

    Assert.IsFalse(falseObjectResults.Any(x => x == intNotEquals));
}
```

## CONTAINS
Checks if the ALL of the provided values are in the extracted values.
### Takes
`DictData` - A `List<KVP<string,string>>`

`Data` - A `List<string>`
### Returns
These rules are processed in this order, once a rule has matched its first clause here, it won't attempt to match the numbered rules. Each rule is `true` if:
1. `dictToCheck` is not empty, and all of the KVP in `DictData` have a Key and Value match in `dictToCheck`
2. The Target is a `List<string>`, and all of the strings in `Data` are contained in `valsToCheck`
3. The Target is a `string`,and all of the strings in `Data` are contained in the string
4. The Target is an `Enum` with the Flags attribute and all of the Flags specified in `Data` are set in the Enum

### Example
```csharp

```

## CONTAINS_ANY
Checks if the ANY of the provided values are in the extracted values.
### Takes
`DictData` - A `List<KVP<string,string>>`

`Data` - A `List<string>` 
### Returns
These rules are processed in this order, once a rule has matched its first clause here, it won't attempt to match the numbered rules. Each rule is `true` if:
1. `dictToCheck` is not empty, and any of the KVP in `DictData` have a Key and Value match in `dictToCheck`
2. The Target is a `List<string>`, and any of the strings in `Data` are contained in `valsToCheck`
3. The Target is a `string`,and any of the strings in `Data` are contained in the string
4. The Target is an `Enum` with the Flags attribute and any of the Flags specified in `Data` are set in the Enum

## GT
Checks if any of the provided ints are Greater Than the extracted values
### Takes
`Data` - A List<string>s representing ints
### Returns
`true` when any of the `Data` when parsed as ints is greater than any of the values in `valsToCheck` parsed as ints.

## LT
Checks if any of the provided ints are Less Than the extracted values
### Takes
`Data` - A List<string> representing ints
### Returns
`true` when any of the `Data` when parsed as ints is less than any of the values in `valsToCheck` parsed as ints.

## WAS_MODIFIED
Checks if the two object states provided differ
### Takes
No Arguments
### Returns
`true` if the two object states appear to be different.

## ENDS_WITH
Checks if any of the strings extracted end with the provided data.
### Takes
`Data` - A `List<string>` of potential endings
### Returns
`true` if any of the strings in `valsToCheck` end with any of the strings in `Data`

## STARTS_WITH
Checks if any of the strings extracted start with the provided data.
### Takes
`Data` - A `List<string>` of potential endings
### Returns
`true` if any of the strings in `valsToCheck` start with any of the strings in `Data`

## IS_NULL
Checks if both object states are null
### Takes
No Arguments
### Returns
`true` if both object states are null

## IS_TRUE
Checks if the object state is a true bool
### Takes
No Arguments
### Returns
`true` if either object state is true

## IS_BEFORE
Checks if the object state is a DateTime and is before any of the times specified in `Data`
### Takes
 `Data` - A List<string> of DateTime.Parse compatible DateTime strings
### Returns
`true` if either object state is a date time and any of the provided DateTimes in `Data` are after it

## IS_AFTER
Checks if the object state is a DateTime and is after any of the times specified in `Data`
### Takes
 `Data` - A List<string> of DateTime.Parse compatible DateTime strings
### Returns
`true` if either object state is a date time and any of the provided DateTimes in `Data` are before it

## IS_EXPIRED
Checks if the object state is a DateTime and is after DateTime.Now when executed
### Takes
No Arguments
### Returns
`true` if either object state is a date time and after DateTime.Now

## CONTAINS_KEY
If dictionary values were extracted if any key in that dictionary matches the provided `Data`
### Takes
 `Data` - A List<string> of dictionary keys to check
### Returns
`true` if any of the `Data` strings are present in `dictToCheck.Keys`

## CUSTOM
Indicates a custom operation
### Takes
`Data` - A List<string>

`DictData` - A List<KeyValuePair<string,string>>

`CustomOperation` - A string identifying the custom operation
### Returns
`true` if:
1. A matching [custom operation delegate](https://github.com/microsoft/OAT/wiki/Delegates#custom-operation) is found
2. That delegate returns true.