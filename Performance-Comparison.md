# Performance Comparison

## Configuration

```ini
BenchmarkDotNet=v0.13.2, OS=Windows 11 (10.0.22621.1555)
12th Gen Intel Core i7-12700K, 1 CPU, 20 logical and 12 physical cores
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

Version |       Method |           Mean |     Error |    StdDev |       Median |  Gen 0 | Gen 1 | Gen 2 | Allocated |
-------:|------------- |---------------:|----------:|----------:|-------------:|-------:|------:|------:|----------:|
  3.7.3 |          GCD |       368.9 ns |   3.26 ns |   4.57 ns |     366.2 ns | 0.1221 |     - |     - |     384 B |
  4.0.0 |          GCD |  187.60 ns | 23.657 ns | 32.381 ns |    209.57 ns |      - |     - |     - |     - |
  3.7.3 | GCDUndefined |       387.7 ns |   3.43 ns |   5.03 ns |     388.0 ns | 0.1221 |     - |     - |     384 B |
  4.0.0 | GCDUndefined |  137.93 ns |  2.172 ns |  3.045 ns |    137.67 ns |      - |     - |     - |     - |
  3.7.3 |       Matrix |       909.8 ns | 201.94 ns | 302.25 ns |     719.2 ns | 0.3052 |     - |     - |     960 B |
  4.0.0 |       Matrix |  115.33 ns |  1.089 ns |  1.527 ns |    115.26 ns |      - |     - |     - |     - |
  3.7.3 |        Count |       482.8 ns |   4.14 ns |   6.07 ns |     484.4 ns | 0.1707 |     - |     - |     536 B |
  4.0.0 |        Count |  191.18 ns |  1.971 ns |  2.950 ns |    189.91 ns |      - |     - |     - |     - |
  3.7.3 |          Exp | 1,392.5 ns |  14.65 ns |  21.92 ns |   1,384.2 ns | 0.1221 |     - |     - |     384 B |
  4.0.0 |          Exp |    1,423.46 ns |  4.347 ns |  6.234 ns |  1,423.97 ns |      - |     - |     - |     - |

## Lexer/Parser Creation

Version |     Method |         Mean |       Error |      StdDev |   Gen 0 |  Gen 1 | Gen 2 | Allocated |
-------:|----------- |-------------:|------------:|------------:|--------:|-------:|------:|----------:|
  3.7.3 | ParserCtor | 113,291.9 ns |   628.47 ns |   921.21 ns | 17.0898 | 4.3945 |     - |  225632 B |
  4.0.0 | ParserCtor |     13.58 ns |    0.176 ns |    0.263 ns |  0.0255 |      - |     - |      80 B |
  4.2.0 | ParserCtor |    158.19 ns |    1.619 ns |    2.424 ns |  0.0880 | 0.0005 |     - |    1152 B |

## Matrix Multiplication

Version |    Method | Size |                 Mean |            Error |           StdDev |           Median |      Gen 0 |     Gen 1 |    Gen 2 |      Allocated |
-------:|---------- |----- |---------------------:|-----------------:|-----------------:|-----------------:|-----------:|----------:|---------:|---------------:|
  3.7.3 | MulMatrix |    2 |           3,708.2 ns |         59.46 ns |         88.99 ns |       3,691.0 ns |     1.0757 |         - |        - |         3354 B |
  4.0.0 | MulMatrix |    2 |        794.62 ns |         9.455 ns |        13.859 ns |        797.79 ns |     0.5579 |         - |        - |     1752 B |
  3.7.3 | MulMatrix |   10 |          41,017.7 ns |        497.93 ns |        745.27 ns |      40,942.1 ns |    19.1040 |         - |        - |        59433 B |
  4.0.0 | MulMatrix |   10 |     32,881.16 ns |     4,501.448 ns |     6,598.163 ns |     33,971.09 ns |    18.8599 |         - |        - |    59160 B |
  3.7.3 | MulMatrix |  100 |      20,690,131.7 ns |    174,078.57 ns |    255,162.11 ns |  20,702,378.1 ns | 14750.0000 | 4000.0000 | 437.5000 | 48588181 B |
  4.0.0 | MulMatrix |  100 | 19,455,383.02 ns | 1,142,768.548 ns | 1,710,442.155 ns | 20,076,128.12 ns | 14531.2500 |  250.0000 |  62.5000 |     48761562 B |

## Vector Multiplication

Version |    Method | Size |            Mean |     Error |    StdDev |      Median |  Gen 0 | Gen 1 | Gen 2 |  Allocated |
-------:|---------- |----- |----------------:|----------:|----------:|------------:|-------:|------:|------:|-----------:|
  3.7.3 | MulVector |    2 |     16,009.7 ns | 122.77 ns | 163.90 ns | 15,987.5 ns | 3.7842 |     - |     - |    11768 B |
  4.0.0 | MulVector |    2 |   204.80 ns |  3.413 ns |  4.784 ns |   204.33 ns | 0.1502 |     - |     - |  472 B |
  3.7.3 | MulVector |   10 |     17,298.8 ns | 109.96 ns | 161.18 ns | 17,294.4 ns | 3.9978 |     - |     - |    12408 B |
  4.0.0 | MulVector |   10 |   596.20 ns |  6.296 ns |  9.030 ns |   593.80 ns | 0.3948 |     - |     - | 1240 B |
  3.7.3 | MulVector |  100 |     28,644.3 ns | 283.39 ns | 415.38 ns | 28,444.0 ns | 6.2866 |     - |     - |    19609 B |
  4.0.0 | MulVector |  100 | 4,425.95 ns | 41.195 ns | 59.081 ns | 4,410.61 ns | 3.1433 |     - |     - | 9880 B |

## Transpose function

Version |          Method |    Size |            Mean |     Error |    StdDev |      Median |  Gen 0 | Gen 1 | Gen 2 |  Allocated |
-------:|---------------- |-------- |----------------:|----------:|----------:|------------:|-------:|------:|------:|-----------:|
  3.7.3 | TransposeMatrix |  (2, 3) |      3,138.6 ns | 121.34 ns | 181.62 ns |  3,062.2 ns | 0.8583 |     - |     - |     2685 B |
  4.0.0 | TransposeMatrix |  (2, 3) |   508.35 ns |  9.440 ns | 14.129 ns |   507.54 ns | 0.3185 |     - |     - | 1000 B |
  3.7.3 | TransposeMatrix | (8, 10) |     12,947.9 ns | 182.09 ns | 266.91 ns | 12,922.7 ns | 1.7853 |     - |     - |     5587 B |
  4.0.0 | TransposeMatrix | (8, 10) | 3,051.69 ns | 31.113 ns | 46.569 ns | 3,043.01 ns | 1.5678 |     - |     - | 4928 B |