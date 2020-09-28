# Performance Comparison

## Configuration

```ini
BenchmarkDotNet=v0.12.1, OS=Windows 10.0.19041.508 (2004/?/20H1)
Intel Core i7-6700HQ CPU 2.60GHz (Skylake), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=3.1.302
  [Host]    : .NET Core 3.1.8 (CoreCLR 4.700.20.41105, CoreFX 4.700.20.41903), X64 RyuJIT
  MediumRun : .NET Core 3.1.8 (CoreCLR 4.700.20.41105, CoreFX 4.700.20.41903), X64 RyuJIT

Job=MediumRun  Toolchain=.NET Core 3.1  IterationCount=15  
LaunchCount=1  WarmupCount=10  
```

## Legend

* 1 μs = 1 Microsecond (0.000001 sec)
* 1 ns = 1 Nanosecond  (0.000000001 sec)

## Processor

Version | Method |         Mean |    Error |   StdDev |   Gen 0 | Gen 1 | Gen 2 |   Allocated |
-------:|------- |-------------:|---------:|---------:|--------:|------:|------:|------------:|
  3.7.2 |  Parse |     178.9 μs |  1.55 μs |  1.45 μs | 20.2637 |     - |     - |    62.28 KB |
  4.0.0 |  Parse | **27.69 μs** | 6.015 μs | 5.626 μs |  1.4648 |     - |     - | **4.55 KB** |
  3.7.2 |  Solve |     246.2 μs |  3.63 μs |  3.03 μs | 30.7617 |     - |     - |    94.68 KB |
  4.0.0 |  Solve | **43.09 μs** | 3.107 μs | 2.594 μs |  3.3569 |     - |     - | **10.4 KB** |

## Differentiator

Version |            Method |         Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 |   Allocated |
-------:|------------------ |-------------:|----------:|----------:|-------:|------:|------:|------------:|
  3.7.2 | ComplexExpression |     9.434 μs | 0.1369 μs | 0.1280 μs | 5.6763 |     - |     - |    17.43 KB |
  4.0.0 | ComplexExpression | **3.146 μs** | 0.1916 μs | 0.1792 μs | 0.4845 |     - |     - | **1.48 KB** |

## Simplifier

Version |   Method |         Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
-------:|--------- |-------------:|----------:|----------:|-------:|------:|------:|----------:|
  3.7.2 | Simplify | **3.847 μs** | 0.0737 μs | 0.0690 μs | 0.0076 |     - |     - |  **32 B** |
  4.0.0 | Simplify |     16.95 μs |  0.611 μs |  0.542 μs | 0.5188 |     - |     - |   1.64 KB |

## TypeAnalyzer

Version |       Method |           Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
-------:|------------- |---------------:|----------:|----------:|-------:|------:|------:|----------:|
  3.7.2 |          GCD |       405.1 ns |   4.86 ns |   4.54 ns | 0.1221 |     - |     - |     384 B |
  4.0.0 |          GCD |   **189.2 ns** |   2.44 ns |   2.28 ns |      - |     - |     - |     **-** |
  3.7.2 | GCDUndefined |       407.3 ns |   2.49 ns |   2.20 ns | 0.1221 |     - |     - |     384 B |
  4.0.0 | GCDUndefined |   **133.2 ns** |   2.89 ns |   2.71 ns |      - |     - |     - |     **-** |
  3.7.2 |       Matrix |       660.6 ns |   7.00 ns |   6.55 ns | 0.3052 |     - |     - |     960 B |
  4.0.0 |       Matrix |   **141.8 ns** |   1.93 ns |   1.81 ns |      - |     - |     - |     **-** |
  3.7.2 |        Count |       511.2 ns |   6.46 ns |   6.04 ns | 0.1707 |     - |     - |     536 B |
  4.0.0 |        Count |   **225.1 ns** |   1.44 ns |   1.28 ns |      - |     - |     - |     **-** |
  3.7.2 |          Exp | **1,460.8 ns** |  17.02 ns |  15.92 ns | 0.1221 |     - |     - |     384 B |
  4.0.0 |          Exp |     1,820.0 ns | 367.12 ns | 343.40 ns |      - |     - |     - |     **-** |

## Lexer/Parser Creation

Version |     Method |          Mean |     Error |    StdDev |   Gen 0 |   Gen 1 | Gen 2 | Allocated |
-------:|----------- |--------------:|----------:|----------:|--------:|--------:|------:|----------:|
  3.7.2 | ParserCtor |      1.270 μs | 0.0216 μs | 0.0191 μs |  0.7954 |       - |     - |   2.44 KB |
  4.0.0 | ParserCtor | **14.047 ns** | 0.2922 ns | 0.2440 ns |  0.0255 |       - |     - |  **80 B** |

## GCD/LCM functions

Version |     Method |         Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
-------:|----------- |-------------:|----------:|----------:|-------:|------:|------:|----------:|
  3.7.2 | GcdExecute |     1.153 μs | 0.0285 μs | 0.0267 μs | 0.2537 |     - |     - |     800 B |
  4.0.0 | GcdExecute | **855.1 ns** | 20.11 ns  | 18.81 ns  | 0.1421 |     - |     - | **408 B** |
  3.7.2 | LcmExecute |     1.145 μs | 0.0547 μs | 0.0511 μs | 0.2537 |     - |     - |     800 B |
  4.0.0 | LcmExecute | **849.9 ns** | 12.12 ns  | 10.12 ns  | 0.1421 |     - |     - | **408 B** |

## Matrix Multiplication

Version |    Method | Size |              Mean |       Error |      StdDev |      Gen 0 |     Gen 1 |    Gen 2 |       Allocated |
-------:|---------- |----- |------------------:|------------:|------------:|-----------:|----------:|---------:|----------------:|
  3.7.2 | MulMatrix |    2 |          3.633 μs |   0.0514 μs |   0.0481 μs |     1.0719 |         - |        - |         3.26 KB |
  4.0.0 | MulMatrix |    2 |      **1.062 μs** |   0.0647 μs |   0.0605 μs |     0.5569 |         - |        - |     **1.71 KB** |
  3.7.2 | MulMatrix |   10 |         31.051 μs |   0.2903 μs |   0.2573 μs |    19.0430 |         - |        - |        57.93 KB |
  4.0.0 | MulMatrix |   10 |     **28.588 μs** |   2.1487 μs |   2.0099 μs |    18.8599 |         - |        - |    **57.77 KB** |
  3.7.2 | MulMatrix |  100 |     21,074.641 μs | 631.3473 μs | 559.6730 μs | 14750.0000 | 3812.5000 | 406.2500 | **47448.63 KB** |
  4.0.0 | MulMatrix |  100 | **16,141.959 μs** | 396.8091 μs | 371.1755 μs | 14500.0000 |  265.6250 |  93.7500 |     47619.18 KB |

## Vector Multiplication

Version |    Method | Size |           Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 |  Allocated |
-------:|---------- |----- |---------------:|----------:|----------:|-------:|------:|------:|-----------:|
  3.7.2 | MulVector |    2 |       15.47 μs |  0.112 μs |  0.105 μs | 3.7842 |     - |     - |   11.49 KB |
  4.0.0 | MulVector |    2 |   **268.0 ns** |  10.20 ns |   9.54 ns | 0.1502 |     - |     - |  **472 B** |
  3.7.2 | MulVector |   10 |       16.20 μs |  0.081 μs |  0.076 μs | 3.9978 |     - |     - |   12.12 KB |
  4.0.0 | MulVector |   10 |   **719.7 ns** |  19.00 ns |  17.77 ns | 0.3948 |     - |     - | **1240 B** |
  3.7.2 | MulVector |  100 |       22.90 μs |  0.147 μs |  0.130 μs | 6.2866 |     - |     - |   19.15 KB |
  4.0.0 | MulVector |  100 | **5,152.1 ns** | 193.28 ns | 180.79 ns | 3.1433 |     - |     - | **9880 B** |

## Transpose function

Version |          Method |    Size |           Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 |  Allocated |
-------:|---------------- |-------- |---------------:|----------:|----------:|-------:|------:|------:|-----------:|
  3.7.2 | TransposeMatrix |  (2, 3) |       2.909 μs | 0.0572 μs | 0.0507 μs | 0.8583 |     - |     - |    2.62 KB |
  4.0.0 | TransposeMatrix |  (2, 3) |   **781.8 ns** | 8.37 ns   | 7.83 ns   | 0.2213 |     - |     - |  **696 B** |
  3.7.2 | TransposeMatrix | (8, 10) |      11.117 μs | 0.2421 μs | 0.2264 μs | 1.7700 |     - |     - |    5.42 KB |
  4.0.0 | TransposeMatrix | (8, 10) | **6,140.5 ns** | 50.72 ns  | 44.96 ns  | 0.9613 |     - |     - | **3024 B** |
