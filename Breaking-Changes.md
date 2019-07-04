## xFunc 4.0.0

* The `ReadOnlyCollection<IToken> tokens` parameter is removed from Token Factories (see [#218](https://github.com/sys27/xFunc/issues/218)).

## xFunc 3.7.0

* All internal constructors of expression was removed (see [#216](https://github.com/sys27/xFunc/issues/216)).
* `ExpressionFactory` was reworked (see [#216](https://github.com/sys27/xFunc/issues/216)).
* `LexerException` -> `TokenizeException` (see [#216](https://github.com/sys27/xFunc/issues/216)).
* `ParserException` -> `ParseException` (see [#216](https://github.com/sys27/xFunc/issues/216)).
* The `DoSimplify` property was removed (see [#220](https://github.com/sys27/xFunc/issues/220)).
* The setter for `Type` property of `Parameter` was removed.
* `Parameter` cannot contain `null` value (see [#222](https://github.com/sys27/xFunc/issues/222)).
* The value of `Parameter` (Constant or ReadOnly) cannot be changed (see [#222](https://github.com/sys27/xFunc/issues/222)).
* Max/MinParameters are removed (see [#223](https://github.com/sys27/xFunc/issues/223)).
* `FunctionToken.CountOfParams` -> `FunctionToken.CountOfParameters`

## xFunc 3.6.0

* `MinParameters`, `MaxParameters`, `ParametersCount` moved from `IExpression` to `IFunctionExpression` (see [#211](https://github.com/sys27/xFunc/issues/211)).

## xFunc 3.5.0

* Changed exceptions, which are thrown by Expressions and Type Analyzer (see [#190](https://github.com/sys27/xFunc/issues/170)).
* Removed ReverseFunctionAttribute (see [#195](https://github.com/sys27/xFunc/issues/195)).
* Variables and user functions are case sensitive (see [#197](https://github.com/sys27/xFunc/issues/197)).

## xFunc 3.2.1

* Removed `Processor.Parse(string, bool)` method (see [#170](https://github.com/sys27/xFunc/issues/170)). Add new property to control simplification of expression: `bool Processor.DoSimplify`.