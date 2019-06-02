## xFunc 3.7.0

* All internal constructors of expression was removed.
* `ExpressionFactory` was reworked.
* `Parser` was simplified, part of code moved to `ExpressionFactory`.
* `LexerException` -> `TokenizeException`.
* `ParserException` -> `ParseException`.

## xFunc 3.5.0

* Changed exceptions, which are thrown by Expressions and Type Analyzer (see [#190](https://github.com/sys27/xFunc/issues/170)).
* Removed ReverseFunctionAttribute (see [#195](https://github.com/sys27/xFunc/issues/195)).
* Variables and user functions are case sensitive (see [#197](https://github.com/sys27/xFunc/issues/197)).

## xFunc 3.2.1

* Removed `Processor.Parse(string, bool)` method (see [#170](https://github.com/sys27/xFunc/issues/170)). Add new property to control simplification of expression: `bool Processor.DoSimplify`.