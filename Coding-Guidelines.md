# Coding Guidelines

* Tab characters should not be used in code. All indentation should be done with 4 space characters.
* Open braces should always be at the beginning of the line after the statement that begins the block. Contents of the brace should be indented by 4 spaces.
* Braces are not used for single statement blocks immediately following a `for`, `foreach`, `if`, `do`, etc. The single statement block should always be on the following line and indented by four spaces.
* Each file should start with a copyright notice. You don’t want to use triple-slash doc comments.
* All methods should use XML doc comments. For internal dev comments, the tag should be used.
* Use implicit typing for local variables when the type of the variable is obvious from the right side of the assignment, or when the precise type is not important.
* Spaces:
    * Do not use a space after the parenthesis and function arguments.
    * Do not use spaces between a function name and parenthesis.
    * Do use a single space before flow control statements.
    * Do use a single space before and after binary operators.
    * Do not use a space before a semi-colon. Do use a space after a semi-colon if there is more on the same line.
* Naming:
	* Do not use an underscore prefix for member variables, e.g. `_foo` (exception: CLS Compatibility - CLSComplaintAttribute, naming: warning CS3005: Identifier 'bla-bla-blah' differing only in case is not CLS-compliant, [Naming conventions (MSDN)](https://msdn.microsoft.com/en-us/library/12a7a7h3(v=vs.110).aspx#naming)).
	* Do use camelCasing for member variables (first word all lowercase, subsequent words initial uppercase).
	* Do use camelCasing for parameters.
	* Do use camelCasing for local variables.
	* Do use PascalCasing for function, property, event, and class names (all words initial uppercase).
	* Do prefix interfaces names with “I”.
* File Organization:
	* Source files should contain only one public type.
	* Source files should be given the name of the public type in the file.
	* Class members should be grouped logically.
	* Using statements should be before the namespace declaration.

[C# Coding Conventions (MSDN)](http://msdn.microsoft.com/en-us/library/ff926074.aspx)