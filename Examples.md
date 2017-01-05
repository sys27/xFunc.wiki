The main class of xFunc library is `Processor`.

### Processor 

It allows you to:

**Parse:**

```csharp
var processor = new Processor();
processor.Parse("2 + 2"); // will return the expression tree
```

_Note: The `Parse` method automatically simplify expression, to control this behavior you can use `DoSimplify` property._

**Solve:**

This method will parse string expression (like `Parse` method) and then calculate it (returns object which implements `IResult` interface). 
 
There is two overloads of this method (common and generic). The common returns just `IResult` (you can access result by `Result` property). The generic allows to return specific implementation of `IResult` (eg. `NumberResult`).

```csharp
var processor = new Processor();
processor.Solve("2 + 2").Result; // will return 4.0 (object)
```

```csharp
var processor = new Processor();
processor.Solve<NumberResult>("2 + 2"); // will return 4.0 (double)
```

**Simplify:**

```csharp
var processor = new Processor();
processor.Simplify("arcsin(sin(x))"); // will return simplified expression = "x"
```

**Differentiate:**

```csharp
var processor = new Processor();
processor.Differentiate("2x"); // will return "x ^ 2"
```

You can specified variable (default is "x") of differentiation:

```csharp
var processor = new Processor();
processor.Differentiate("2y", new Variable("y")); // will return "y ^ 2"
```

### Lexer

**Tokenize:**

Converts specified string to list of tokens (token will implement `IToken` interface).

```csharp
var lexer = new Lexer();
lexer.Tokenize("sin(x)"); // ["sine", "open bracket", "x", "close bracket"]
```

### Parser

**Parse:**

The `Parse` method builds expression tree based on list of tokens (you can get it from lexer).

```csharp
var parser = new Parser();
parser.Parse(tokens); // will return the expression tree
```