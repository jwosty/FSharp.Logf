```

BenchmarkDotNet v0.15.8, macOS 27.2.1 (26B131) [Darwin 27.2.0]
Apple M1 Pro, 1 CPU, 10 logical and 10 physical cores
.NET SDK 10.0.404
  [Host]    : .NET 10.0.15 (10.0.15, 10.0.1526.53008), Arm64 RyuJIT armv8.0-a DEBUG
  .NET 10.0 : .NET 10.0.15 (10.0.15, 10.0.1526.53008), Arm64 RyuJIT armv8.0-a

Job=.NET 10.0  Runtime=.NET 10.0  InvocationCount=1  
UnrollFactor=1  

```
| Method                | size  | provider          | Mean         | Error       | StdDev      | Median       | Ratio  | RatioSD |
|---------------------- |------ |------------------ |-------------:|------------:|------------:|-------------:|-------:|--------:|
| **NoParams**              | **10000** | **NullLogger**        |     **141.4 μs** |     **2.19 μs** |     **2.05 μs** |     **141.6 μs** |   **1.00** |    **0.02** |
| LogfNoParams          | 10000 | NullLogger        |   3,320.6 μs |    65.42 μs |    82.74 μs |   3,345.0 μs |  23.49 |    0.66 |
| OneParam              | 10000 | NullLogger        |     304.9 μs |     5.17 μs |     9.45 μs |     303.9 μs |   2.16 |    0.07 |
| LogfOneParam          | 10000 | NullLogger        |   8,702.0 μs |   895.78 μs | 2,467.23 μs |   7,728.4 μs |  61.57 |   17.39 |
| TwoParams             | 10000 | NullLogger        |     325.3 μs |     5.71 μs |     7.01 μs |     326.1 μs |   2.30 |    0.06 |
| LogfTwoParams         | 10000 | NullLogger        |  12,968.0 μs |   257.04 μs |   663.50 μs |  12,797.6 μs |  91.75 |    4.84 |
| TwoParamsNoop         | 10000 | NullLogger        |     326.9 μs |     6.47 μs |     9.88 μs |     326.3 μs |   2.31 |    0.08 |
| LogfTwoParamsNoop     | 10000 | NullLogger        |  12,627.8 μs |   185.67 μs |   266.28 μs |  12,542.2 μs |  89.35 |    2.24 |
| TenParams             | 10000 | NullLogger        |     869.3 μs |    16.69 μs |    17.14 μs |     873.0 μs |   6.15 |    0.15 |
| LogfTenParams         | 10000 | NullLogger        |  52,968.9 μs |   890.39 μs |   832.87 μs |  53,208.0 μs | 374.77 |    7.78 |
| LogfTenParamsPercentA | 10000 | NullLogger        |  52,830.7 μs |   767.32 μs |   717.75 μs |  52,880.4 μs | 373.79 |    7.22 |
|                       |       |                   |              |             |             |              |        |         |
| **NoParams**              | **10000** | **SerilogFileLogger** |  **30,672.1 μs** |   **613.31 μs** | **1,594.08 μs** |  **30,555.2 μs** |   **1.00** |    **0.07** |
| LogfNoParams          | 10000 | SerilogFileLogger |  33,471.6 μs |   668.43 μs | 1,467.21 μs |  33,427.8 μs |   1.09 |    0.07 |
| OneParam              | 10000 | SerilogFileLogger |  33,101.0 μs |   861.33 μs | 2,415.28 μs |  32,568.7 μs |   1.08 |    0.10 |
| LogfOneParam          | 10000 | SerilogFileLogger |  44,298.8 μs |   878.02 μs | 1,583.25 μs |  43,974.8 μs |   1.45 |    0.09 |
| TwoParams             | 10000 | SerilogFileLogger |  34,201.6 μs |   669.08 μs | 1,727.12 μs |  34,023.1 μs |   1.12 |    0.08 |
| LogfTwoParams         | 10000 | SerilogFileLogger |  50,722.1 μs | 1,010.17 μs | 1,542.64 μs |  50,732.4 μs |   1.66 |    0.10 |
| TwoParamsNoop         | 10000 | SerilogFileLogger |     540.6 μs |    10.43 μs |    14.96 μs |     537.6 μs |   0.02 |    0.00 |
| LogfTwoParamsNoop     | 10000 | SerilogFileLogger |  12,799.9 μs |   185.10 μs |   282.67 μs |  12,846.3 μs |   0.42 |    0.02 |
| TenParams             | 10000 | SerilogFileLogger |  46,053.6 μs |   852.72 μs | 1,722.53 μs |  46,227.8 μs |   1.51 |    0.09 |
| LogfTenParams         | 10000 | SerilogFileLogger | 107,754.4 μs | 1,944.45 μs | 2,910.36 μs | 107,819.3 μs |   3.52 |    0.20 |
| LogfTenParamsPercentA | 10000 | SerilogFileLogger | 111,541.6 μs | 2,201.88 μs | 2,939.44 μs | 111,846.2 μs |   3.65 |    0.20 |
