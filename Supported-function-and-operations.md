## Maths

### Common

Function (Operation) | Class | Alternative input | Remarks
--- | --- | --- | ---
abs(x) | [Abs.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Abs.cs) | none
lg(x) | [Lg.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Lg.cs) | none
ln(x) | [Ln.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Ln.cs) | none
log(base, x) | [Log.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Log.cs) | none
root(x) | [Root.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Root.cs) | none
sqrt(x) | [Sqrt.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Sqrt.cs) | none
exp(x) | [Exp.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Exp.cs) | e
fact(x) | [Fact.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Fact.cs) | x!
gcd(x, y) | [GCD.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/GCD.cs) | gcf(x, y); hcf(x, y) | Also you can use more than 2 parameters. Example, gcd(4, 8, 16)
lcm(x, y) | [LCM.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/LCM.cs) | scm(x, y) | Also you can use more than 2 parameters. Example, lcm(4, 8, 16)

### Trigonometric and inverse

Function | Class | Alternative input
--- | --- | ---
sin(x) | [Sin.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Sin.cs) | none
cos(x) | [Cos.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Cos.cs) | none
tan(x) | [Tan.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Tan.cs) | tg(x)
cot(x) | [Cot.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Cot.cs) | ctg(x)
sec(x) | [Sec.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Sec.cs) | none
csc(x) | [Csc.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Csc.cs) | cosec(x)
arcsin(x) | [Arcsin.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Arcsin.cs) | none
arccos(x) | [Arccos.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Arccos.cs) | none
arctan(x) | [Arctan.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Arctan.cs) | arctg(x)
arccot(x) | [Arccot.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Arccot.cs) | arcctg(x)
arcsec(x) | [Arcsec.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Arcsec.cs) | none
arccsc(x) | [Arccsc.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Arccsc.cs) | arccosec(x)

### Hyperbolic and inverse

Function | Class | Alternative input
--- | --- | ---
sinh(x) | [Sin.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Sinh.cs) | sh(x)
cosh(x) | [Cos.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Cosh.cs) | ch(x)
tanh(x) | [Tan.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Tanh.cs) | th(x)
coth(x) | [Cot.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Coth.cs) | cth(x)
sech(x) | [Sec.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Sech.cs) | none
csch(x) | [Csc.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Csch.cs) | none
arsinh(x) | [Arcsin.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Arsinh.cs) | arsh(x)
arcosh(x) | [Arccos.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Arcosh.cs) | arch(x)
artanh(x) | [Arctan.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Artanh.cs) | arth(x)
arcoth(x) | [Arccot.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Arcoth.cs) | arcth(x)
arsech(x) | [Arcsec.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Arsech.cs) | none
arcsch(x) | [Arccsc.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Trigonometric/Arcsch.cs) | none

### Bitwise

Function (Operation) | Class | Alternative input
--- | --- | ---
not(x) | [Not.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Bitwise/Not.cs) | ~x
x and y | [And.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Bitwise/And.cs) | x & y
x or y | [Or.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Bitwise/Or.cs) | x &#124; y
x xor y | [XOr.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Bitwise/XOr.cs) | none

### Additional

Function (Operation) | Class | Alternative input | Remarks
--- | --- | --- | ---
def(name, value) | [Define.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Define.cs) | name := value
undef(name) | [Undefine.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Undefine.cs) | none
deriv(f, var) | [Derivate.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Derivate.cs) | none | Also you can use this function with one parameter (an expression), "var" = "x". Example, deriv(sin(x)).
simplify(exp) | [Simplify.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Simplify.cs) | none

### Constants

Name | Value | Alternative name
--- | --- | ---
pi | Math.Pi | π
e | Math.E | exp(x)

## Logics

### Common

Function (Operation) | Class | Alternative input
--- | --- | ---
not(x) | [Not.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Logics/Expressions/Not.cs) | !x
x and y | [And.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Logics/Expressions/And.cs) | x & y
x or y | [Or.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Logics/Expressions/Or.cs) | x &#124; y
x eq y | [Equality.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Logics/Expressions/Equality.cs) | x -> y; x => y
x impl y | [Implication.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Logics/Expressions/Implication.cs) | x <-> y; x <=> y
x nand y | [NAnd.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Logics/Expressions/NAnd.cs) | none
x nor y | [NOr.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Logics/Expressions/NOr.cs) | none

### Constants

Name | Value | Alternative name
--- | --- | ---
true | true | t
false | false | f