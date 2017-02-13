The current article covers parsing process (basic concepts) which is used in xFunc.

This process includes the following steps:
* Lexical analysis
* Syntactic analysis

[![Main Flow](https://raw.githubusercontent.com/wiki/sys27/xFunc/images/main_flow.png)](https://raw.githubusercontent.com/wiki/sys27/xFunc/images/main_flow.png)

#### Lexical analysis

The lexical analysis is the process of converting a sequence of characters into a sequence of tokens. The lexical analysis is represented by the [Lexer](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Lexer.cs) class. All supported tokens are placed in [xFunc.Maths.Tokens](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Tokens) namespace.

[![Lexer UML Class Diagram](https://raw.githubusercontent.com/wiki/sys27/xFunc/images/lexer_uml.png)](https://raw.githubusercontent.com/wiki/sys27/xFunc/images/lexer_uml.png)

The lexer uses regular expressions to match strings to tokens. 

#### Syntactic analysis (or parsing)

The parsing is the process of analyzing sequence of tokens and building expression tree. The syntactic analysis is represented by the [Parser](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Parser.cs) class. All supported expressions are placed in [xFunc.Maths.Expressions](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions) namespace.

UML

The parser converts list of tokens from infix notation to Reverse Polish notation. It allows us to get rid of brackets and determine the priority of operators. Then tokens list (RPN) is converted to expression tree (to convert token to expression parses uses [IExpressionFactory](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/IExpressionFactory.cs)).

#### Expression Factory

The expression factory is required part of parsing process. It creates (converts) lexer tokens from expression objects.

#### Processor

The main entry point of library is the [Processor](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Processor.cs) class. It combines all features from different classes.

### More

[Lexical analysis](https://en.wikipedia.org/wiki/Lexical_analysis)  
[Syntactic analysis](https://en.wikipedia.org/wiki/Parsing)  
[Reverse Polish notation](https://en.wikipedia.org/wiki/Reverse_Polish_notation)