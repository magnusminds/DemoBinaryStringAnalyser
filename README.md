# Binary String Analyser: LINQ vs for-loop in C#

A small .NET 8 console app that checks whether a binary string is "good", implemented twice (LINQ and a for-loop) so you can compare readability and timing.

A string is **good** when it:

- is not empty and has an even length,
- contains only `0` and `1`, and
- has the same number of `0`s and `1`s.

## Structure

| Path | Purpose |
|---|---|
| `BinaryStringAnalyser/Interface/IValidateBinaryString.cs` | Shared validation contract |
| `BinaryStringAnalyser/Repository/LinqAnalyser.cs` | LINQ implementation |
| `BinaryStringAnalyser/Repository/ForloopAnalyser.cs` | For-loop implementation |
| `BinaryStringAnalyser/Program.cs` | Runs sample inputs through both and prints elapsed ticks |
| `BinaryStringAnalyser.Tests/` | MSTest unit tests |

## Run

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) or later.

```bash
dotnet run --project BinaryStringAnalyser
dotnet test
```

## Example results

| Input | Good? | Reason |
|---|---|---|
| `01`, `0011`, `1010` | Yes | Equal counts |
| `110` | No | Odd length |
| `10AA` | No | Invalid characters |

The printed tick counts are a quick illustration, not a benchmark. Use [BenchmarkDotNet](https://benchmarkdotnet.org/) for reliable measurements.

## About MagnusMinds

Built by [MagnusMinds IT Solution](https://github.com/magnusminds), a software engineering company working with .NET, Azure, AI and cloud technologies.

[.NET Core development services](https://www.magnusminds.net/dot-net-core-development-services-company) · [Case studies](https://www.magnusminds.net/case-studies) · [Contact us](https://www.magnusminds.net/contact-us)
