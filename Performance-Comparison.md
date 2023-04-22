# Performance Comparison

## Configuration

```ini
BenchmarkDotNet=v0.13.2, OS=Windows 11 (10.0.22621.1555)
12th Gen Intel Core i7-12700K, 1 CPU, 20 logical and 12 physical cores

.NET Core SDK=7.0.203
  [Host]    : .NET Core 3.1.32 (CoreCLR 4.700.22.55902, CoreFX 4.700.22.56512), X64 RyuJIT
  MediumRun : .NET Core 3.1.32 (CoreCLR 4.700.22.55902, CoreFX 4.700.22.56512), X64 RyuJIT

.NET Core SDK=7.0.203
  [Host]    : .NET Core 5.0.17 (CoreCLR 5.0.1722.21314, CoreFX 5.0.1722.21314), X64 RyuJIT
  MediumRun : .NET Core 5.0.17 (CoreCLR 5.0.1722.21314, CoreFX 5.0.1722.21314), X64 RyuJIT

.NET SDK=7.0.203
  [Host]    : .NET 7.0.5 (7.0.523.17405), X64 RyuJIT AVX2
  MediumRun : .NET 7.0.5 (7.0.523.17405), X64 RyuJIT AVX2

Job=MediumRun  Toolchain=.NET 7.0  IterationCount=15  
LaunchCount=2  WarmupCount=10  
```

## Legend

* 1 μs = 1 Microsecond (0.000001 sec)
* 1 ns = 1 Nanosecond  (0.000000001 sec)

## Processor

Version | Method |             Mean |       Error |      StdDev |   Gen 0 |  Gen 1 | Gen 2 |   Allocated |
-------:|------- |-----------------:|------------:|------------:|--------:|-------:|------:|------------:|
  3.7.3 |  Parse |      78,419.8 ns |   329.78 ns |   483.39 ns |  4.7607 | 0.1221 |     - |     63768 B |
  4.0.0 |  Parse |    12,326.261 ns |  25.9143 ns |  38.7873 ns |  0.3510 |      - |     - |      4760 B |
  4.2.0 |  Parse |     14,280.65 ns |   31.498 ns |   47.145 ns |  0.3510 |      - |     - |      4760 B |
  3.7.3 |  Solve |     110,433.5 ns |   477.49 ns |   684.80 ns |  7.3242 | 0.1221 |     - |     96952 B |
  4.0.0 |  Solve |    20,222.479 ns | 126.8572 ns | 189.8740 ns |  0.7935 |      - |     - |     10672 B |
  4.2.0 |  Solve |     24,980.62 ns |  646.366 ns |  967.450 ns |  0.7935 |      - |     - |     10672 B |

## Differentiator

Version |            Method |            Mean |     Error |     StdDev |  Gen 0 |  Gen 1 | Gen 2 |  Allocated |
-------:|------------------ |----------------:|----------:|-----------:|-------:|-------:|------:|-----------:|
  3.7.3 | ComplexExpression |      4,524.2 ns |  52.00 ns |   76.22 ns | 1.3580 | 0.0534 |     - |    17776 B |
  4.0.0 | ComplexExpression |    1,361.200 ns | 6.6820 ns | 10.0013 ns | 0.1144 |      - |     - |     1520 B |
  4.2.0 | ComplexExpression |     1,364.53 ns |  8.869 ns |  13.275 ns | 0.1144 |      - |     - |     1520 B |

## Simplifier

Version |   Method |           Mean |        Error |       StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
-------:|--------- |---------------:|-------------:|-------------:|-------:|------:|------:|----------:|
  3.7.3 | Simplify |     1,835.4 ns |     11.21 ns |     16.78 ns | 0.0019 |     - |     - |      32 B |
  4.0.0 | Simplify |   5,803.574 ns |   57.0363 ns |   85.3693 ns | 0.1221 |     - |     - |    1680 B |
  4.2.0 | Simplify |   11,440.32 ns |    16.215 ns |    22.195 ns | 0.1526 |     - |     - |    2064 B |

## TypeAnalyzer

Version |       Method |           Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
-------:|------------- |---------------:|----------:|----------:|-------:|------:|------:|----------:|
  3.7.3 |          GCD |       172.5 ns |   0.76 ns |   1.14 ns | 0.0293 |     - |     - |     384 B |
  4.0.0 |          GCD |      58.592 ns | 0.1330 ns | 0.1950 ns |      - |     - |     - |         - |
  4.2.0 |          GCD |       88.29 ns |  0.301 ns |  0.441 ns |      - |     - |     - |         - |
  3.7.3 | GCDUndefined |       162.2 ns |   0.42 ns |   0.59 ns | 0.0293 |     - |     - |     384 B |
  4.0.0 | GCDUndefined |      40.116 ns | 0.5337 ns | 0.7989 ns |      - |     - |     - |         - |
  4.2.0 | GCDUndefined |       58.05 ns |  0.377 ns |  0.553 ns |      - |     - |     - |         - |
  3.7.3 |       Matrix |       267.8 ns |   1.21 ns |   1.81 ns | 0.0734 |     - |     - |     960 B |
  4.0.0 |       Matrix |      51.385 ns | 0.3044 ns | 0.4557 ns |      - |     - |     - |         - |
  4.2.0 |       Matrix |       68.92 ns |  0.313 ns |  0.468 ns |      - |     - |     - |         - |
  3.7.3 |        Count |       207.6 ns |   0.56 ns |   0.84 ns | 0.0410 |     - |     - |     536 B |
  4.0.0 |        Count |      76.609 ns | 0.4034 ns | 0.6039 ns |      - |     - |     - |         - |
  4.2.0 |        Count |      118.34 ns |  0.634 ns |  0.929 ns |      - |     - |     - |         - |
  3.7.3 |          Exp |       530.2 ns |   3.89 ns |   5.83 ns | 0.0286 |     - |     - |     384 B |
  4.0.0 |          Exp |     503.695 ns | 3.5987 ns | 5.3864 ns |      - |     - |     - |         - |
  4.2.0 |          Exp |      814.45 ns |  4.514 ns |  6.756 ns |      - |     - |     - |         - |

## Lexer/Parser Creation

Version |     Method |         Mean |       Error |      StdDev |   Gen 0 |  Gen 1 | Gen 2 | Allocated |
-------:|----------- |-------------:|------------:|------------:|--------:|-------:|------:|----------:|
  3.7.3 | ParserCtor | 113,291.9 ns |   628.47 ns |   921.21 ns | 17.0898 | 4.3945 |     - |  225632 B |
  4.0.0 | ParserCtor |     13.58 ns |    0.176 ns |    0.263 ns |  0.0255 |      - |     - |      80 B |
  4.2.0 | ParserCtor |    158.19 ns |    1.619 ns |    2.424 ns |  0.0880 | 0.0005 |     - |    1152 B |

## Matrix Multiplication

Version |    Method | Size |                 Mean |            Error |           StdDev |      Gen 0 |     Gen 1 |    Gen 2 |      Allocated |
-------:|---------- |----- |---------------------:|-----------------:|-----------------:|-----------:|----------:|---------:|---------------:|
  3.7.3 | MulMatrix |    2 |           1,637.9 ns |          8.34 ns |         12.23 ns |     0.2537 |         - |        - |         3308 B |
  4.0.0 | MulMatrix |    2 |           370.562 ns |        1.4323 ns |        2.1439 ns |     0.1340 |         - |        - |         1752 B |
  4.2.0 | MulMatrix |    2 |            356.30 ns |         1.954 ns |         2.802 ns |     0.1340 |         - |        - |         1752 B |
  3.7.3 | MulMatrix |   10 |          13,029.3 ns |         35.28 ns |         51.71 ns |     4.5471 |    0.2289 |        - |        59256 B |
  4.0.0 | MulMatrix |   10 |        11,423.315 ns |       56.9934 ns |       83.5402 ns |     4.5166 |    0.1526 |        - |        59160 B |
  4.2.0 | MulMatrix |   10 |         11,250.54 ns |        87.557 ns |       131.051 ns |     4.5166 |    0.1678 |        - |        59160 B |
  3.7.3 | MulMatrix |  100 |       6,256,884.9 ns |     40,987.92 ns |     61,348.79 ns |  3726.5625 | 1007.8125 | 328.1250 |     48592482 B |
  4.0.0 | MulMatrix |  100 |     4,408,720.716 ns |   34,904.9203 ns |   52,244.0413 ns |  3734.3750 |  445.3125 |        - |     48765544 B |
  4.2.0 | MulMatrix |  100 |      4,957,632.24 ns |    94,222.186 ns |   141,027.332 ns |  3734.3750 |  171.8750 |  70.3125 |     48764566 B |

## Vector Multiplication

Version |    Method | Size |            Mean |     Error |    StdDev |  Gen 0 |  Gen 1 | Gen 2 |  Allocated |
-------:|---------- |----- |----------------:|----------:|----------:|-------:|-------:|------:|-----------:|
  3.7.3 | MulVector |    2 |     34,040.3 ns | 127.14 ns | 190.30 ns | 1.4648 |      - |     - |    19513 B |
  4.0.0 | MulVector |    2 |       96.512 ns | 0.2526 ns | 0.3541 ns | 0.0360 |      - |     - |      472 B |
  4.2.0 | MulVector |    2 |       104.68 ns |  0.648 ns |  0.970 ns | 0.0360 |      - |     - |      472 B |
  3.7.3 | MulVector |   10 |     36,026.8 ns |  70.70 ns | 103.63 ns | 1.5259 |      - |     - |    20153 B |
  4.0.0 | MulVector |   10 |      261.963 ns | 2.9266 ns | 4.2897 ns | 0.0944 |      - |     - |     1240 B |
  4.2.0 | MulVector |   10 |       271.18 ns |  0.704 ns |  1.010 ns | 0.0944 |      - |     - |     1240 B |
  3.7.3 | MulVector |  100 |     39,256.0 ns | 177.87 ns | 260.72 ns | 2.0752 |      - |     - |    27353 B |
  4.0.0 | MulVector |  100 |    2,038.777 ns | 3.1982 ns | 4.6878 ns | 0.7553 | 0.0038 |     - |     9880 B |
  4.2.0 | MulVector |  100 |     2,143.08 ns | 11.230 ns | 16.106 ns | 0.7553 | 0.0038 |     - |     9880 B |

## Transpose function

Version |          Method |    Size |            Mean |      Error |     StdDev |  Gen 0 |  Gen 1 | Gen 2 |  Allocated |
-------:|---------------- |-------- |----------------:|-----------:|-----------:|-------:|-------:|------:|-----------:|
  3.7.3 | TransposeMatrix |  (2, 3) |      1,659.3 ns |   10.32 ns |   14.46 ns | 0.2041 |      - |     - |     2681 B |
  4.0.0 | TransposeMatrix |  (2, 3) |      267.139 ns | 15.4494 ns | 23.1239 ns | 0.0763 |      - |     - |     1000 B |
  4.2.0 | TransposeMatrix |  (2, 3) |       226.23 ns |   2.755 ns |   4.123 ns | 0.0763 |      - |     - |     1000 B |
  3.7.3 | TransposeMatrix | (8, 10) |      5,369.2 ns |   12.63 ns |   18.51 ns | 0.4349 |      - |     - |     5697 B |
  4.0.0 | TransposeMatrix | (8, 10) |    1,511.605 ns |  4.1380 ns |  6.1936 ns | 0.3738 | 0.0038 |     - |     4928 B |
  4.2.0 | TransposeMatrix | (8, 10) |     1,735.86 ns |   5.118 ns |   7.661 ns | 0.3757 | 0.0038 |     - |     4928 B |