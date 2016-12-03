### Common

Function (Operation) | Class | Alternative input | Remarks
--- | --- | --- | ---
abs(x) | [Abs.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Abs.cs) | none
x + y | [Add.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Add.cs) | none
ceil(x) | [Ceil.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Ceil.cs) | none
name := value | [Define.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Define.cs) | f(x) := sin(x), def(name, value)
deriv(f*, var, point) | [Derivate.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Derivate.cs) | none | * - is required parameter. Defaults: var = "x", point = null.
x / y | [Div.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Div.cs) | none 
exp(x) | [Exp.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Exp.cs) | e
x! | [Fact.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Fact.cs) | fact(x)
floor(x) | [Floor.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Floor.cs) | none
gcd(x, y) | [GCD.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/GCD.cs) | gcf(x, y); hcf(x, y) | Also you can use more than 2 parameters. Example, gcd(4, 8, 16)
lb(x) | [Lb.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Lb.cs) | log2(x)
lcm(x, y) | [LCM.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/LCM.cs) | scm(x, y) | Also you can use more than 2 parameters. Example, lcm(4, 8, 16)
lg(x) | [Lg.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Lg.cs) | none
ln(x) | [Ln.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Ln.cs) | none
log(base, x) | [Log.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Log.cs) | none
x % y | [Mod.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Mod.cs) | mod(x, y)
x * y | [Mul.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Mul.cs) | none
x ^ y | [Pow.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Pow.cs) | none 
root(x) | [Root.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Root.cs) | none 
round(x, y) | [Round.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Round.cs) | none 
simplify(exp) | [Simplify.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Simplify.cs) | none
sqrt(x) | [Sqrt.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Sqrt.cs) | none
x - y | [Sub.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Sub.cs) | none
-x | [UnaryMinus.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/UnaryMinus.cs) | none
undef(name) | [Undefine.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Undefine.cs) | none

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
sinh(x) | [Sinh.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Hyperbolic/Sinh.cs) | sh(x)
cosh(x) | [Cosh.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Hyperbolic/Cosh.cs) | ch(x)
tanh(x) | [Tanh.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Hyperbolic/Tanh.cs) | th(x)
coth(x) | [Coth.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Hyperbolic/Coth.cs) | cth(x)
sech(x) | [Sech.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Hyperbolic/Sech.cs) | none
csch(x) | [Csch.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Hyperbolic/Csch.cs) | none
arsinh(x) | [Arcsinh.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Hyperbolic/Arsinh.cs) | arsh(x)
arcosh(x) | [Arccosh.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Hyperbolic/Arcosh.cs) | arch(x)
artanh(x) | [Arctanh.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Hyperbolic/Artanh.cs) | arth(x)
arcoth(x) | [Arccoth.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Hyperbolic/Arcoth.cs) | arcth(x)
arsech(x) | [Arcsech.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Hyperbolic/Arsech.cs) | none
arcsch(x) | [Arccsch.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Hyperbolic/Arcsch.cs) | none

### Complex Numbers

Function (Operation) | Class | Alternative input
--- | --- | ---
a + bi | [ComplexNumber.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/ComplexNumbers/ComplexNumber.cs) | a + b°
conjugate(x) | [Conjugate.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/ComplexNumbers/Conjugate.cs) | none
im(x) | [Im.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/ComplexNumbers/Im.cs) | imaginary(x)
phase(x) | [Phase.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/ComplexNumbers/Phase.cs) | none
re(x) | [Re.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/ComplexNumbers/Re.cs) | real(x)
reciprocal(x) | [Reciprocal.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/ComplexNumbers/Reciprocal.cs) | none

### Matrix

Function | Class | Alternative input
--- | --- | ---
{exp, exp} | [Vector.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Matrices/Vector.cs) | none
{{exp, exp}, {exp, exp}} | [Matrix.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Matrices/Matrix.cs) | none 
determinant(matrix) | [Determinant.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Matrices/Determinant.cs) | det(matrix)
transpose(matrix/vector) | [Transpose.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Matrices/Transpose.cs) | none
inverse(matrix) | [Inverse.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Matrices/Inverse.cs) | none

### Statistical

Function (Operation) | Class | Alternative input
--- | --- | --- | ---
avg(params...) | [Avg.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Statistical/Avg.cs) | avg({vector})
min(params...) | [Min.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Statistical/Min.cs) | min({vector})
max(params...) | [Max.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Statistical/Max.cs) | max({vector}) | none
product(params...) | [Product.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Statistical/Product.cs) | product({vector})
sum(params...) | [Sum.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Statistical/Sum.cs) | sum({vector}) | none

### Bitwise And Logical

Function (Operation) | Class | Alternative input
--- | --- | ---
not(x) | [Not.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Bitwise/Not.cs) | ~x
x and y | [And.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Bitwise/And.cs) | x & y
x or y | [Or.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Bitwise/Or.cs) | x &#124; y
x xor y | [XOr.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Maths/Expressions/Bitwise/XOr.cs) | none
x eq y | [Equality.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Logics/Expressions/Equality.cs) | x -> y; x => y
x impl y | [Implication.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Logics/Expressions/Implication.cs) | x <-> y; x <=> y
x nand y | [NAnd.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Logics/Expressions/NAnd.cs) | none
x nor y | [NOr.cs](https://github.com/sys27/xFunc/blob/master/xFunc.Logics/Expressions/NOr.cs) | none

### Programming

Function (Operation) | Class | Alternative input
--- | --- | ---
+= | [AddAssign.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/AddAssign.cs) | none
&amp;&amp; | [And.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/And.cs) | none
-- | [Dec.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/Dec.cs) | none
/= | [DivAssign.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/DivAssign.cs) | none
== | [Equal.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/Equal.cs) | none
for(body, init, cond, iter) | [For.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/For.cs) | none
&gt;= | [GreaterOrEqual.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/GreaterOrEqual.cs) | none
&gt; | [GreaterThan.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/GreaterThan.cs) | none
if(cond, than, else) | [If.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/If.cs) | if(cond, than)
++ | [Inc.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/Inc.cs) | none
&lt;= | [LessOrEqual.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/LessOrEqual.cs) | none
&lt; | [LessThan.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/LessThan.cs) | none
*= | [MulAssign.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/MulAssign.cs) | none
!= | [NotEqual.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/NotEqual.cs) | none
&#124;&#124; | [Or.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/Or.cs) | none
-= | [SubAssign.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/SubAssign.cs) | none
while(body, cond) | [While.cs](https://github.com/sys27/xFunc/tree/master/xFunc.Maths/Expressions/Programming/While.cs) | none

### Constants

Name | Value | Alternative name
--- | --- | ---
pi | Math.Pi | π
e | Math.E | exp(x)
g | 9.80665
c | 299792458