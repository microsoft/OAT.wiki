# Analysis Rules

Logical Analyzer operates by checking if Rules apply to targeted objects. This page documents the format for specifying those rules.

# Specifying Rules

Rules are defined in a JSON file provided by the user or embedded in the build.  The Rules file is Deserialized into a [RuleFile](https://microsoft.github.io/AttackSurfaceAnalyzer/api/AttackSurfaceAnalyzer.Objects.RuleFile.html) Object and processed by the Analysis engine against each object with a matching [Result Type](https://microsoft.github.io/AttackSurfaceAnalyzer/api/AttackSurfaceAnalyzer.Types.RESULT_TYPE.html).

This is a simple `analyses.json` file with a single rule.

```json
{
  "Rules": [
    {
      "Name": "Privileged ports",
      "Description": "Flag when privileged ports are opened.",
      "Flag": "WARNING",
      "ResultType": "PORT",
      "Clauses": [
        {
          "Field": "port",
          "Operation": "LT",
          "Data": [
            "1024"
          ]
        }
      ]
    }
  ],
 "DefaultLevels": {
      "PORT": "INFORMATION",
      "FILE": "DEBUG",
      "SERVICE": "INFORMATION",
      "CERTIFICATE": "INFORMATION",
      "USER": "INFORMATION",
      "REGISTRY": "DEBUG",
      "FIREWALL": "INFORMATION",
      "COM": "INFORMATION",
      "LOG": "DEBUG"
  }
}
```

## Rules

The Rules section is a List of [Rules](https://github.com/microsoft/LogicalAnalyzer/blob/main/LogicalAnalyzer/Rule.cs). If no Rules are present, only the DefaultLevels (if present) will be applied.

# Rule Basics

A `Rule` contains 
* a `Name` string
* a `Severity` int
* an optional `Description` string
* an optional List of 0 or more `Clauses` ([Clause](https://github.com/microsoft/LogicalAnalyzer/blob/main/LogicalAnalyzer/Clause.cs))
* an optional boolean `Expression` string
* an optional `Target` string

## Rule matching
A `Rule` matches an Object when:
* The Object's type maps to the specified `Target` OR `Target` is null
* AND any of
    1. the rule has no `Clauses` 
    2. the rule has no `Expression` AND all its `Clauses` are true
    3. the evaluation of the `Expression` is true

## Clause Basics

A `Clause` contains:
* An `Operation` ([OPERATION](https://github.com/microsoft/LogicalAnalyzer/blob/main/LogicalAnalyzer/Operation.cs))
* A `Field` that the Clause applies to.  This can be any property or field, or any sub-property or sub-field.
* A `Label` (required if using an `Expression` in the associated `Rule`). The Label may contain any characters other than spaces and parenthesis.
* An optional List<string>, `Data` as appropriate depending on the `Operation`.
* An optional Dictionary<string,string>, `DictData` as appropriate depending on the `Operation`.

## Expressions

The `Expression` in a rule is a user specified boolean expression across the defined `Clauses`' Labels in the `Rule`.

These are some examples of Valid Expressions:
```
FOO
FOO AND BAR
FOO OR BAR NAND BAZ OR (BAT123 XOR $B@A%N)
```

Expressions can be created using any of the standard [boolean operators](https://github.com/microsoft/LogicalAnalyzer/blob/main/LogicalAnalyzer/BoolOperator.cs) in addition to parenthesis.

```
OR
AND
NOR
NAND
XOR
NOT
```
# Verifying Your Rules

To see if your rules are valid you can check if they have any violations.  Each violation includes a message explaining the issue and where it is occurring.

```csharp
var analyzer = new Analyzer();
var violations = analyzer.EnumerateRuleIssues(rules)
```

# Rule Examples

## Simple Rule
This is an example of a simple rule from the [toll system demo](https://github.com/microsoft/LogicalAnalyzer/blob/main/LogicalAnalyzer.Tests/VehicleDemo.cs) in the tests.

```csharp
new VehicleRule("Normal Car"){
    Cost = 3,
    Severity = 1,
    Target = "Vehicle",
    Clauses = new List<Clause>()
    {
        new Clause("Weight", OPERATION.GT)
        {
            Data = new List<string>()
            {
                "1000"
            }
        }
    }
}
```
## Rule With Expression
This is an example of a more complicated rule which uses an `OR` based `Expression` in order to match the hosts file on Windows, Linux and Mac systems with one rule.
```csharp
new VehicleRule("Overweight or long")
{
    Cost = 10,
    Severity = 3,
    Expression = "Weight OR Axles",
    Target = "Vehicle",
    Clauses = new List<Clause>()
    {
        new Clause("Weight", OPERATION.GT)
        {
            Label = "Weight",
            Data = new List<string>()
            {
                "4000"
            }
        },
        new Clause("Axles", OPERATION.GT)
        {
            Label = "Axles",
            Data = new List<string>()
            {
                "2"
            }
        }
    }
},
```