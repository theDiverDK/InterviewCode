# Interview Code

A C# console application created for a programming interview assignment. It reads device records from a CSV file and applies composable filters to demonstrate data validation and extensible filtering.

## What it does

- Loads device records from `InterviewCode/input.csv`.
- Displays devices that have a 10-digit serial number and a non-empty name.
- Includes additional filter examples for empty names and serial numbers that begin with `9`.
- Contains unit tests for the filters and empty/null device-list behavior.

## Project layout

- `InterviewCode/` — console application, CSV reader, device model, and filter extensions.
- `InterviewCodeUnitTest/` — unit tests.
- `Interview assignment v1.2.pdf` — original assignment brief.

## Run

Open `InterviewCode.sln` in Visual Studio, restore NuGet packages, and run the `InterviewCode` project. The program expects `input.csv` to be available in its working directory.

From a terminal with a compatible .NET SDK, you can also try:

```bash
dotnet restore InterviewCode.sln
dotnet run --project InterviewCode/InterviewCode.csproj
```

## Tests

Run the unit-test project from Visual Studio's Test Explorer or with a compatible test runner after restoring packages.
