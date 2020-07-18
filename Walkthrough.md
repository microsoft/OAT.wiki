This is a quick walkthrough of using Logical Analyzer to build a toll processing system and then a weigh station.  The sample code is available in the [tests](https://github.com/microsoft/LogicalAnalyzer/blob/main/LogicalAnalyzer.Tests/VehicleDemo.cs)

## Our Target Object

In this case we are going to be operating on Vehicles.  So we create a simple vehicle class with a mix of fields and properties.
```csharp
class Vehicle
{
    public int Weight;
    public int Axles { get; set; }
    public int Occupants { get; set; }
}
```

## Our Rules

Lets start with a basic rule. Vehicles over 1000 weight need to pay a toll.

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
},
```

Now this leaves out motorcycles, so lets add a smaller toll for them
```csharp
new VehicleRule("Motorcycle"){
    Cost = 1,
    Severity = 0,
    Target = "Vehicle",
    Clauses = new List<Clause>()
    {
        new Clause("Weight", OPERATION.LT)
        {
            Data = new List<string>()
            {
                "1001"
            }
        }
    }
}
```

Trucks cause a lot of wear on roads, so we could add a higher toll based on axles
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
}
```

And finally we want to encourage carpooling so we add a lower toll for carpools.
```csharp
new VehicleRule("Carpool Car"){
    Cost = 2,
    Severity = 2,
    Target = "Vehicle",
    Expression = "WeightGT1000 AND WeightLT4000 AND OccupantsGT2",
    Clauses = new List<Clause>()
    {
        new Clause("Weight", OPERATION.GT)
        {
            Label = "WeightGT1000",
            Data = new List<string>()
            {
                "1000"
            }
        },
        new Clause("Weight", OPERATION.LT)
        {
            Label = "WeightLT4000",
            Data = new List<string>()
            {
                "4000"
            }
        },
        new Clause("Occupants", OPERATION.GT)
        {
            Label = "OccupantsGT2",
            Data = new List<string>()
            {
                "2"
            }
        },
    }
}
```

## Putting It Together

Now we can take our list of rules and calculate the cost for each vehicle

```csharp
// This gets the maximum severity rule that is applied and gets the cost of that rule, if no rules 0 cost
int GetCost(Vehicle vehicle, Analyzer analyzer, IEnumerable<Rule> rules)
{
    return ((VehicleRule)analyzer.Analyze(rules, vehicle)
        .MaxBy(x => x.Severity).FirstOrDefault())?.Cost ?? 0;
}
```

Let's create a couple vehicles and see how much toll they would pay

```csharp
var truck = new Vehicle()
{
    Weight = 20000,
    Axles = 5,
    Occupants = 1
};

var car = new Vehicle()
{
    Weight = 3000,
    Axles = 2,
    Occupants = 1
};

var carpool = new Vehicle()
{
    Weight = 3000,
    Axles = 2,
    Occupants = 3
};

var motorcycle = new Vehicle()
{
    Weight = 1000,
    Axles = 2,
    Occupants = 1
};

var analyzer = new Analyzer();

Assert.IsTrue(GetCost(truck, analyzer, rules) == 10);
Assert.IsTrue(GetCost(car, analyzer, rules) == 3);
Assert.IsTrue(GetCost(carpool, analyzer, rules) == 2);
Assert.IsTrue(GetCost(motorcycle, analyzer, rules) == 1);
```

## Extending Logical Analyzer

The next step might be to create a rule that checks if a truck is over its capacity. 

We can accomplish this by extending Logical Analyzer with custom [Delegates](https://github.com/microsoft/LogicalAnalyzer/wiki/Delegates).

Our delegate for the overweight operation for example looks like this:
```csharp
public (bool Applies, bool Result) OperationDelegate(Clause clause, 
    IEnumerable<string>? valsToCheck, IEnumerable<KeyValuePair<string, string>> dictToCheck, 
    object? state1, object? state2)
{
    if (clause.CustomOperation == "OVERWEIGHT")
    {
        if (state1 is Vehicle vehicle)
        {
            if (vehicle.Weight > vehicle.Capacity)
            {
                return (true, true);
            }
            return (true, false);
        }
    }
    return (false, false);
}
```

And the rule for overweight vehicles looks like this:
```csharp
new VehicleRule("Overweight")
{
    Cost = 50,
    Severity = 9,
    Expression = "Overweight AND gt2Axles",
    Target = "Vehicle",
    Clauses = new List<Clause>()
    {
        new Clause(OPERATION.CUSTOM)
        {
            Label = "Overweight",
            CustomOperation = "OVERWEIGHT"
        },
        new Clause("Axles", OPERATION.GT)
        {
            Label = "gt2Axles",
            Data = new List<string>()
            {
                "2"
            }
        }
    }
}
```

```csharp
var overweightTruck = new Vehicle()
{
    Weight = 30000,
    Capacity = 20000,
    Axles = 5,
    Occupants = 1
};

var analyzer = new Analyzer();
analyzer.CustomOperationDelegates.Add(OperationDelegate);
Assert.IsTrue(GetCost(overweightTruck, analyzer, rules) == 50);
```

Before processing we should validate our rules to make sure they don't have any issues.

If we haven't declared a validation delegate that declares it has validated the clause the rules will fail to validate.
```csharp
var analyzer = new Analyzer();

var issues = analyzer.EnumerateRuleIssues(rules); // 1 issue
Assert.IsTrue(issues.Any());
```
To fix this we write a validation delegate and add it to the analyzer
```csharp
## Extending Rule Validation
Once you have a custom operation you'll also want to ensure that rules written to that operation are valid.

```csharp
public IEnumerable<Violation> OperationValidationDelegate(Rule r, Clause c)
{
    if (c.CustomOperation == "OVERWEIGHT")
    {
        if (r.Target != "Vehicle")
        {
            yield return new Violation("Overweight operation requires a Vehicle object", r, c);
        }

        if (c.Data != null || c.DictData != null)
        {
            yield return new Violation("Overweight operation takes no data.", r, c);
        }
    }
}
```
Now we add our custom delegate and we should be able to validate without issue.
```
analyzer.CustomOperationValidationDelegates.Add(OperationValidationDelegate);

var issues = analyzer.EnumerateRuleIssues(rules);
Assert.IsFalse(issues.Any());
```

## More Complex Objects

Let's say we want to leverage our toll processor and create some logic for a weigh station. This requires some more complex objects:

```csharp
class Vehicle
{
    public int Weight;
    public int Axles { get; set; }
    public int Occupants { get; set; }
    public int Capacity { get; set; }
    public Driver? Driver { get; set; }
}

class Driver
{
    public DriverLicense? License { get; set; }
}

class DriverLicense
{
    public Endorsements Endorsements { get; set; }
    public DateTime Expiration { get; set; }
}
```

And we create some basic rules for our weigh station.  First we want want to check to make sure the driver has a cdl.  We can directly access the Endorsements field using dot notation and use the Contains operation on the Enum Flags.
```csharp
    new VehicleRule("No CDL")
    {
        Cost = 100,
        Severity = 3,
        Target = "Vehicle",
        Expression = "NOT Has_Cdl",
        Clauses = new List<Clause>()
        {
            new Clause("Driver.License.Endorsements", OPERATION.CONTAINS)
            {
                Label = "Has_Cdl",
                Data = new List<string>()
                {
                    "CDL"
                }
            }
        }
    }
```
Next we might also want to check that the license isn't expired.
```csharp
    new VehicleRule("Expired License"){
        Cost = 75,
        Severity = 1,
        Target = "Vehicle",
        Clauses = new List<Clause>()
        {
            new Clause("Driver.License.Expiration", OPERATION.IS_EXPIRED)
            {
            }
        }
    }
```
Lets Create some trucks and run them through.
```csharp
var truck = new Vehicle()
{
    Weight = 20000,
    Capacity = 20000,
    Driver = new Driver() { 
        License = new DriverLicense() 
        { 
            Endorsements = Endorsements.CDL | Endorsements.Auto, 
            Expiration = DateTime.Now.AddYears(1) 
        } 
    }
};

var overweightTruck = new Vehicle()
{
    Weight = 30000,
    Capacity = 20000,
    Driver = new Driver() 
    { 
        License = new DriverLicense() 
        { 
            Endorsements = Endorsements.CDL | Endorsements.Auto, 
            Expiration = DateTime.Now.AddYears(1) 
        } 
    }
};

var expiredLicense = new Vehicle()
{
    Weight = 20000,
    Capacity = 20000,
    Driver = new Driver() 
    { 
        License = new DriverLicense() 
        { 
            Endorsements = Endorsements.CDL | Endorsements.Auto, 
            Expiration = DateTime.Now.AddYears(-1) 
        } 
    }
};

var noCdl = new Vehicle()
{
    Weight = 20000,
    Capacity = 20000,
    Driver = new Driver() 
    { 
        License = new DriverLicense() 
        { 
            Endorsements = Endorsements.Auto, 
            Expiration = DateTime.Now.AddYears(1) 
        } 
    }
};

var analyzer = new Analyzer();
analyzer.CustomOperationDelegates.Add(OperationDelegate);
analyzer.CustomOperationValidationDelegates.Add(OperationValidationDelegate);

var issues = analyzer.EnumerateRuleIssues(rules).ToList();

Assert.IsFalse(issues.Any()); // No issues with our rules

Assert.IsTrue(!analyzer.Analyze(rules, truck).Any()); // Compliant - no rules matched
Assert.IsTrue(analyzer.Analyze(rules, overweightTruck).Any(x => x.Name == "Overweight"));
Assert.IsTrue(analyzer.Analyze(rules, noCdl).Any(x => x.Name == "No CDL"));
Assert.IsTrue(analyzer.Analyze(rules, expiredLicense).Any(x => x.Name == "Expired License"));
```
