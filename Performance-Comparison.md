# Performance Comparison

## Configuration

```ini
BenchmarkDotNet=v0.12.1, OS=Windows 10.0.19041.450 (2004/?/20H1)
Intel Core i7-6700HQ CPU 2.60GHz (Skylake), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=3.1.302
  [Host]    : .NET Core 3.1.7 (CoreCLR 4.700.20.36602, CoreFX 4.700.20.37001), X64 RyuJIT
  MediumRun : .NET Core 3.1.7 (CoreCLR 4.700.20.36602, CoreFX 4.700.20.37001), X64 RyuJIT

Job=MediumRun  Toolchain=.NET Core 3.1  IterationCount=15  
LaunchCount=1  WarmupCount=10 
```

## Legend

* 1 μs = 1 Microsecond (0.000001 sec)
* 1 ns = 1 Nanosecond  (0.000000001 sec)

## Processor

Version | Method |         Mean |    Error |   StdDev |   Gen 0 | Gen 1 | Gen 2 |    Allocated |
-------:|------- |-------------:|---------:|---------:|--------:|------:|------:|-------------:|
  3.7.1 |  Parse |     198.7 μs |  4.76 μs |  4.45 μs | 20.2637 |     - |     - |     62.27 KB |
  4.0.0 |  Parse | **46.49 μs** | 0.630 μs | 0.559 μs | 1.7090  |     - |     - |   **5.3 KB** |
  3.7.1 |  Solve |     269.4 μs | 14.21 μs | 13.30 μs | 30.7617 |     - |     - |     94.68 KB |
  4.0.0 |  Solve | **68.37 μs** | 0.751 μs | 0.702 μs | 3.9063  |     - |     - | **12.09 KB** |

## Differentiator

Version |            Method |         Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 |   Allocated |
-------:|------------------ |-------------:|----------:|----------:|-------:|------:|------:|------------:|
  3.7.1 | ComplexExpression |     9.953 μs | 0.2308 μs | 0.2159 μs | 5.6763 |     - |     - |    17.43 KB |
  4.0.0 | ComplexExpression | **3.921 μs** | 0.0530 μs | 0.0496 μs | 1.2817 |     - |     - | **3.93 KB** |

## Simplifier

Version |   Method |         Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
-------:|--------- |-------------:|----------:|----------:|-------:|------:|------:|----------:|
  3.7.1 | Simplify |     3.714 μs | 0.0458 μs | 0.0428 μs | 0.0076 |     - |     - |      32 B |
  4.0.0 | Simplify | **1.818 μs** | 0.0238 μs | 0.0223 μs |      - |     - |     - |     **-** |

## TypeAnalyzer

Version |       Method |           Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
-------:|------------- |---------------:|----------:|----------:|-------:|------:|------:|----------:|
  3.7.1 |          GCD |       407.1 ns |  4.17 ns  |  3.90 ns  | 0.1221 |     - |     - |     384 B |
  4.0.0 |          GCD |   **315.1 ns** |   3.64 ns |   3.40 ns | 0.0124 |     - |     - |  **40 B** |
  3.7.1 | GCDUndefined |       604.8 ns | 95.67 ns  | 89.49 ns  | 0.1221 |     - |     - |     384 B |
  4.0.0 | GCDUndefined |   **210.8 ns** |   4.36 ns |   4.08 ns | 0.0126 |     - |     - |  **40 B** |
  3.7.1 |       Matrix |       886.7 ns | 42.82 ns  | 40.05 ns  | 0.3052 |     - |     - |     960 B |
  4.0.0 |       Matrix |   **315.1 ns** |   3.47 ns |   3.24 ns | 0.0505 |     - |     - | **160 B** |
  3.7.1 |        Count |   **667.0 ns** | 38.78 ns  | 36.27 ns  | 0.1707 |     - |     - |     536 B |
  4.0.0 |        Count |       742.4 ns |  39.57 ns |  37.01 ns | 0.0124 |     - |     - |  **40 B** |
  3.7.1 |          Exp | **2,078.3 ns** | 86.96 ns  | 81.34 ns  | 0.1221 |     - |     - |     384 B |
  4.0.0 |          Exp |     3,027.4 ns | 230.43 ns | 215.55 ns | 0.0114 |     - |     - |  **40 B** |

## Lexer/Parser Creation

Version |     Method |          Mean |     Error |    StdDev |   Gen 0 |   Gen 1 | Gen 2 | Allocated |
-------:|----------- |--------------:|----------:|----------:|--------:|--------:|------:|----------:|
  3.7.1 |  LexerCtor |    301.016 μs | 5.1426 μs | 4.8103 μs | 65.4297 | 17.5781 |     - | 217.91 KB |
  4.0.0 |  LexerCtor |  **1.947 ns** | 0.1417 ns | 0.1325 ns |  0.0076 |       - |     - |  **24 B** |
  3.7.1 | ParserCtor |      1.270 μs | 0.0216 μs | 0.0191 μs |  0.7954 |       - |     - |   2.44 KB |
  4.0.0 | ParserCtor | **14.047 ns** | 0.2922 ns | 0.2440 ns |  0.0255 |       - |     - |  **80 B** |

## GCD/LCM functions

Version |     Method |         Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
-------:|----------- |-------------:|----------:|----------:|-------:|------:|------:|----------:|
  3.7.1 | GcdExecute |     1.153 μs | 0.0285 μs | 0.0267 μs | 0.2537 |     - |     - |     800 B |
  4.0.0 | GcdExecute | **855.1 ns** | 20.11 ns  | 18.81 ns  | 0.1421 |     - |     - | **448 B** |
  3.7.1 | LcmExecute |     1.145 μs | 0.0547 μs | 0.0511 μs | 0.2537 |     - |     - |     800 B |
  4.0.0 | LcmExecute | **849.9 ns** | 12.12 ns  | 10.12 ns  | 0.1421 |     - |     - | **448 B** |

## Matrix Multiplication

Version |    Method | Size |              Mean |       Error |      StdDev |      Gen 0 |     Gen 1 |    Gen 2 |    Allocated |
-------:|---------- |----- |------------------:|------------:|------------:|-----------:|----------:|---------:|-------------:|
  3.7.1 | MulMatrix |    2 |          3.668 μs |   0.0801 μs |   0.0710 μs |     1.0757 |         - |        - |      3.28 KB |
  4.0.0 | MulMatrix |    2 |      **1.306 μs** |   0.0138 μs |   0.0130 μs |     0.4425 |         - |        - |  **1.36 KB** |
  3.7.1 | MulMatrix |   10 |     **33.540 μs** |   0.1677 μs |   0.1486 μs |    19.0430 |         - |        - |      57.9 KB |
  4.0.0 | MulMatrix |   10 |         46.832 μs |   0.7752 μs |   0.7251 μs |    17.7612 |         - |        - | **54.42 KB** |
  3.7.1 | MulMatrix |  100 |     19,888.019 μs | 176.8139 μs | 165.3918 μs | 14781.2500 | 4000.0000 | 437.5000 |  47448.62 KB |
  4.0.0 | MulMatrix |  100 | **17,924.321 μs** | 256.9705 μs | 227.7976 μs | 14562.5000 | 406.2500  | 125.0000 |  47374.79 KB |

## Vector Multiplication

Version |    Method | Size |           Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 |  Allocated |
-------:|---------- |----- |---------------:|----------:|----------:|-------:|------:|------:|-----------:|
  3.7.1 | MulVector |    2 |       15.47 μs |  0.126 μs |  0.118 μs | 3.7842 |     - |     - |   11.49 KB |
  4.0.0 | MulVector |    2 |   **357.9 ns** |   4.22 ns |   3.94 ns | 0.1249 |     - |     - |  **392 B** |
  3.7.1 | MulVector |   10 |       16.40 μs |  0.191 μs |  0.178 μs | 3.9978 |     - |     - |   12.12 KB |
  4.0.0 | MulVector |   10 | **1,118.9 ns** |  12.72 ns |  11.28 ns | 0.3281 |     - |     - | **1032 B** |
  3.7.1 | MulVector |  100 |       24.29 μs |  0.167 μs |  0.157 μs | 6.3477 |     - |     - |   19.15 KB |
  4.0.0 | MulVector |  100 | **9,413.7 ns** | 112.43 ns | 105.17 ns | 2.6245 |     - |     - | **8232 B** |

## Transpose function

Version |          Method |    Size |           Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 |  Allocated |
-------:|---------------- |-------- |---------------:|----------:|----------:|-------:|------:|------:|-----------:|
  3.7.1 | TransposeMatrix |  (2, 3) |       2.909 μs | 0.0572 μs | 0.0507 μs | 0.8583 |     - |     - |    2.62 KB |
  4.0.0 | TransposeMatrix |  (2, 3) |   **781.8 ns** | 8.37 ns   | 7.83 ns   | 0.2213 |     - |     - |  **696 B** |
  3.7.1 | TransposeMatrix | (8, 10) |      11.117 μs | 0.2421 μs | 0.2264 μs | 1.7700 |     - |     - |    5.42 KB |
  4.0.0 | TransposeMatrix | (8, 10) | **6,140.5 ns** | 50.72 ns  | 44.96 ns  | 0.9613 |     - |     - | **3024 B** |
