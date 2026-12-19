---
title: Profiling
description: Profile a Cratis .NET application with your IDE or dotnet-trace, collect a Speedscope trace and open the resulting JSON file to inspect performance.
---
# Profiling

If you have an IDE like Visual Studio or Jetbrains Rider, you can use the built in profiler of these.

[Dotnet-trace](https://docs.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-trace) offers a simple way to collect profiling
telemetry. This can then be used with [Speedscope](https://www.speedscope.app) by importing the result.

Navigate to the project you want to profile and run the following:

```shell
dotnet-trace collect --format Speedscope -- dotnet bin/Debug/<target framework>/<name of assembly>.dll
```

> Note: You'll see a file called **dotnet_<date_time>.speedscope.json** file, this is the one you'll upload to Speedscope.

## Walkthrough: profile a specification run

This example profiles the specification project of a Cratis repository, to see where setup time goes. The same steps work for any executable project.

### 1. Install the tool

`dotnet-trace` is a .NET global tool. Install it once:

```shell
dotnet tool install --global dotnet-trace
```

If it is already installed, `dotnet tool update --global dotnet-trace` updates it. Check with `dotnet-trace --version`.

### 2. Build the project

Profile the configuration you care about. Release matches what CI runs; Debug gives clearer stack frames. Build from the repository root as described in [building](building.md):

```shell
dotnet build --configuration Release
```

The output goes to `bin/<configuration>/<target framework>/` inside the project folder. Chronicle builds `net11.0` by default; Arc builds `net10.0` and `net11.0`, so pick one folder.

### 3. Collect the trace

Run the project's assembly under the tool, from the project folder:

```shell
cd Source/Kernel/Storage.Sql.Specs
dotnet-trace collect --format Speedscope -- dotnet bin/Release/net11.0/Cratis.Chronicle.Storage.Sql.Specs.dll
```

The assembly name is the `AssemblyName` in the project's `.csproj`. That project starts PostgreSQL and SQL Server containers, so Docker must be running; choose another project if you do not want that. The collection ends when the process exits. Press Enter to stop a long run early. The tool also writes the raw `.nettrace` file, and the Speedscope file is emitted under the same output name. Use `-o <name>.nettrace` to choose the name, or `--duration dd:hh:mm:ss` to stop after a fixed time.

### 4. Open the result

The tool writes a file ending in `.speedscope.json` in the current folder. Open [speedscope.app](https://www.speedscope.app) in a browser and drop the file onto the page. The file is read in the browser.

- **Time Order** shows the call stack over time. Use it to see when setup runs.
- **Left Heavy** merges identical stacks, so the widest frames are where the most time is spent.
- **Sandwich** lists methods by total and self time. Sort by *Total* to find the setup or discovery call that dominates.

### 5. Act on it

Read the inclusive time of the suspect method. If one constructor or discovery call accounts for most of the run, fix it where the data originates rather than skipping specifications. A flat profile means the cost is elsewhere, such as container startup or process start. Collect again after the change and compare the two files.

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| `dotnet-trace: command not found` | The global tools folder is not on your `PATH`. Add `~/.dotnet/tools` and open a new shell. |
| The trace is empty or has very few samples | The process ended before it started work. Check that it runs without the tool, and profile a longer-running scenario. |
| The `dotnet` command cannot find the DLL | The path does not match the target framework you built. List `bin/<configuration>/` to see which framework folders exist. |
| Frames show addresses instead of method names | Collect from a Debug build, or keep symbols next to the assemblies. |
