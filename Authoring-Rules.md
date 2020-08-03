OAT operates by checking if Rules apply to targeted objects. This page documents the format for specifying those rules.

# Rule Basics

A `Rule` contains 
* `Name` string
* `Severity` int
* `Description` string (optional)
* `Clauses` List<[Clause](https://github.com/microsoft/OAT/blob/main/OAT/Clause.cs)> (optional) 
* `Expression` string (optional) the boolean expression to calculate over the clauses
* `Target` string - Name of the object to apply to (optional)

## Rule matching
A `Rule` matches an Object when:
* The Object's type maps to the specified `Target` OR `Target` is null
* AND any of
    1. The rule has no `Clauses` 
    2. The rule has no `Expression` AND all its `Clauses` are true
    3. The evaluation of the `Expression` is true

## Clause Basics

A `Clause` contains:
* An `Operation` to be applied.  The result of the Clause is the result of the Operation and its data. See [Operations](https://github.com/microsoft/OAT/wiki/Operations).
* A `Field` that the Clause applies to.  This can be any property or field, or any sub-property or sub-field.  If null the object itself is used.
* A `Label` (recommended if using an `Expression` in the associated `Rule`). The Label may contain characters other than whitespace and parentheses.
* `Data` a `List<string>`, as appropriate depending on the `Operation`.
* `DictData` a `Dictionary<string,string>`, as appropriate depending on the `Operation`.
* `Invert`, an optional boolean indicating if the result of the Clause should be inverted
* `Capture`, an optional boolean indicating if the result of the Clause should be captured

Clauses for Custom Operations also contain
* A `CustomOperation` specifier
    1. Required if using a [Delegate](https://github.com/microsoft/OAT/wiki/)
    2. Optional if using a Script
* They may include a [Script](https://github.com/microsoft/OAT/wiki/Scripts) to execute
    * Must be null if using a Delegate

## Expressions

The `Expression` in a rule is a user specified boolean expression across the defined `Clauses`' Labels in the `Rule`.  Expressions are evaluated left to right, parenthesis are respected.  Clause evaluation may be shortcutted when logically appropriate except that marking `Capture = true` will always ensure a clause runs.

These are some examples of Valid Expressions:
```
FOO
FOO AND BAR
FOO OR BAR NAND NOT BAZ OR (BAT123 XOR $B@A%N)
0 AND 1
0 AND FOO NOR 2
```

These are some examples of Invalid Expressions
```
FOO BAR OR     // Each clause must be separated by an operator
((FOO OR BAR ) // Parenthesis must be balanced
F(OO OR BA)R   // Clause Labels may not contain parenthesis
F OO OR B AR   // Clause Labels may not contain spaces
FOO O R BAR    // Operations may not contain spaces
( FOO OR BAR ) // Parenthesis may not be separated from the label by a space
```

Expressions can be created using any of the standard [boolean operators](https://github.com/microsoft/OAT/blob/main/OAT/BoolOperator.cs) in addition to parenthesis.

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
This is an example of a simple rule from the [toll system demo](https://github.com/microsoft/OAT/blob/main/OAT.Tests/VehicleDemo.cs) in the [walkthrough](https://github.com/microsoft/OAT/wiki/Walkthrough).

This rule checks if a Vehicle object's VehicleType field is Equals to `Car`.

```csharp
new VehicleRule("Normal Car"){
    Cost = 3,
    Severity = 1,
    Target = "Vehicle",
    Clauses = new List<Clause>()
    {
        new Clause(Operation.Equals, "VehicleType")
        {
            Data = new List<string>()
            {
                "Car"
            }
        }
    }
},
```
## Rule With Expression
This is an example of a more complicated rule which uses an `AND` based `Expression` in order to match Cars that have more than two passengers.

```csharp
new VehicleRule("Carpool Car"){
    Cost = 2,
    Severity = 2,
    Target = "Vehicle",
    Expression = "IsCar AND OccupantsGT2",
    Clauses = new List<Clause>()
    {
        new Clause(Operation.Equals, "VehicleType")
        {
            Label = "IsCar",
            Data = new List<string>()
            {
                "Car"
            }
        },
        new Clause(Operation.GreaterThan, "Occupants")
        {
            Label = "OccupantsGT2",
            Data = new List<string>()
            {
                "2"
            }
        },
    }
},
```

## Expression with Implicit Labels
In addition to labeling a clause you can use the index of the clause you want to reference.

```csharp
var implicitClauseLabels = new Rule(RuleName)
{
    Target = "TestObject",
    Expression = "0 OR 1",
    Clauses = new List<Clause>()
    {
        new Clause(Operation.Equals, "StringField")
        {
            Data = new List<string>()
            {
                "MagicWord"
            }
        },
        new Clause(Operation.IsTrue, "BoolField")
    }
};
```

You can also mix implicit and explicit labels
```csharp
var mixedClauseLabels = new Rule(RuleName)
{
    Target = "TestObject",
    Expression = "0 OR Label",
    Clauses = new List<Clause>()
    {
        new Clause(Operation.Equals, "StringField")
        {
            Data = new List<string>()
            {
                "MagicWord"
            }
        },
        new Clause(Operation.IsTrue, "BoolField")
        {
            Label = "Label"
        }
    }
};
```