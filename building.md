---
title: Building
description: Build and test Cratis projects with the required .NET, Node.js and Docker tools, using dotnet build and dotnet test from the root solution or your IDE.
---
# Building

All Cratis projects follow the same structure and way of building.

## Prerequisites

The repositories use one or more of the following technologies:

- [.NET SDK 11](https://dotnet.microsoft.com/download/dotnet/11.0) (the SDK version in each repository's `global.json`; the libraries target .NET 10 and .NET 11)
- [Node JS version 23 or later](https://nodejs.org/) (the `engines` field of the JavaScript repositories requires `>=23.0.0`)
- [Docker](https://www.docker.com/products/docker-desktop)

## Build and Test

All C#-based projects are added to the solution file at the root level, so you can
build from the root:

```shell
dotnet build
```

Similarly with the specifications you can do:

```shell
dotnet test
```

If you're using an IDE such as Visual Studio, Rider or similar, open the solution file at
the root and run the build or tests from within the IDE.

## C# projects

Each repository pins its SDK in `global.json` at the root. Chronicle, Arc and Fundamentals pin `11.0.101` with `rollForward` set to `latestFeature`, so any newer .NET 11 SDK feature band works. Check what you have installed:

```shell
dotnet --list-sdks
dotnet --version
```

Arc compiles its libraries for both `net10.0` and `net11.0`, in Debug as well as Release. To keep a local Debug build short, Arc accepts a single framework. Pass the same value to restore and build:

```shell
dotnet restore -p:CratisDebugSingleTargetFramework=net11.0
dotnet build -p:CratisDebugSingleTargetFramework=net11.0
```

Chronicle builds `net11.0` unless you set the `ChronicleTfm` property (or environment variable), for example to `net10.0`. It targets both frameworks only when packaging.

Some specification projects are executables (Chronicle's `Storage.Sql.Specs` sets `<OutputType>Exe</OutputType>`), so after a build you can run the assembly directly with `dotnet`. The [profiling page](profiling.md) does this to collect a trace.

## JavaScript and TypeScript packages

Repositories with JavaScript packages (Arc, Fundamentals, Components and the Chronicle Workbench) use Yarn 4 workspaces. The Yarn version is pinned in the `packageManager` field of `package.json` and is provided by Corepack, so do not install Yarn globally. If your Node.js installation does not include Corepack, install it with `npm install --global corepack@latest`, as the Fundamentals workflow does. From the folder that holds `package.json`:

```shell
corepack enable
yarn install
yarn build
yarn test
```

In Arc, Fundamentals and Components each of these commands runs the matching task in every workspace through `run-task-on-workspaces.js`, and `yarn ci` runs each workspace's `ci` script (clean, lint, build and test). In the Chronicle Workbench, `yarn ci` runs `yarn test`, `yarn lint:ci` and the TypeScript checks. To work on a single package, run the same script from that package's folder, for example `yarn build` or `yarn test`. `yarn lint` fixes what it can; use `yarn lint:ci` to only report.

Continuous integration installs with `yarn install --immutable`, which fails if `yarn.lock` would change. Run it locally before you push a dependency change.

## Docker

Docker is needed in two places:

- **Integration tests** start containers for the database and the Chronicle server. Docker must be running before you run them. Chronicle's `integration.runsettings` selects the integration tests and `specs.runsettings` excludes them. Some specification projects also start containers; Chronicle's `Storage.Sql.Specs` runs PostgreSQL and SQL Server specs that way. See Chronicle's integration test guide for the lanes and images.
- **Building the Chronicle images**. A Chronicle build without `-p:DisableDockerBuild=true` also builds the local kernel images (`cratis/chronicle:local-development` and `cratis/chronicle:local-development-slim`). The production and development images are built by `dockerize.sh` in the Chronicle repository, which publishes the server for `linux-x64` and `linux-arm64`, builds the Workbench and runs `docker build` against the files under `Docker/`. It tags images with a `local-` prefix and does not push.

To build without Docker and without regenerating TypeScript proxies, as the CI build job does:

```shell
dotnet build --configuration Release -p:DisableProxyGenerator=true -p:DisableDockerBuild=true
```

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| The `dotnet` command reports that a compatible SDK was not found | The installed SDK is older than the `global.json` version. Install a .NET 11 SDK and check with `dotnet --list-sdks`. |
| A Debug build is slow | Debug builds run the analyzers. In Arc, use `-p:CratisDebugSingleTargetFramework=net11.0` and, for compile-only checks, `-p:RunAnalyzers=false -p:EnforceCodeStyleInBuild=false`. |
| `yarn` reports an unsupported package manager version, or an old Yarn runs | Run `corepack enable` and run `yarn` again from inside the repository. |
| `yarn install --immutable` fails | `yarn.lock` is out of date. Run `yarn install`, then commit the lockfile. |
| An integration test fails to start a container | Docker is not running. Start it and run the test again. For Chronicle, build without `-p:DisableDockerBuild=true` so the local image matches your working tree. |
| A spec behaves differently on CI | CI builds in Release. Run the same configuration with `dotnet test --configuration Release`. |
