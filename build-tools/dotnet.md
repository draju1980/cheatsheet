# .NET

[Back to Build tools](README.md)

## The CI build

```bash
dotnet restore --locked-mode
dotnet build   --no-restore -c Release
dotnet test    --no-build   -c Release --logger trx --collect "XPlat Code Coverage"
dotnet publish --no-build   -c Release -o out src/Api/Api.csproj
```

- `--no-restore` and `--no-build` stop each step from repeating the one before.
- Every step needs the same `-c Release`. `dotnet build` and `dotnet test` default to `Debug`.
- Deploy the **publish** folder. `bin/` lacks some of the files you need.

## Daily commands

| Command | Use |
|---|---|
| `dotnet --info` | SDKs, runtimes and paths |
| `dotnet --list-sdks` | Installed SDKs (for building) |
| `dotnet --list-runtimes` | Installed runtimes (for running) |
| `dotnet add package NAME --version X.Y.Z` | Add a package |
| `dotnet list package --outdated` | List newer versions |
| `dotnet list package --vulnerable --include-transitive` | List known vulnerabilities in the whole tree |
| `dotnet nuget why PROJECT PACKAGE` | Show why a package is there |
| `dotnet test --filter "FullyQualifiedName~Orders"` | Run some of the tests |
| `dotnet nuget locals all --clear` | Clear the package cache |

## Pin the versions

`global.json` pins the SDK:

```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature"
  }
}
```

The lock file pins the packages. Turn it on in the project file, then commit `packages.lock.json`:

```xml
<PropertyGroup>
  <RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>
</PropertyGroup>
```

.NET 8 and .NET 9 stopped getting security fixes in November 2026. Use .NET 10 (LTS).

## Publish modes

| Mode | Command | Server needs | Size |
|---|---|---|---|
| Framework-dependent | `dotnet publish -c Release` | the matching runtime | small |
| Self-contained | `dotnet publish -c Release -r linux-x64 --self-contained` | nothing | large |

With self-contained, a runtime security fix reaches you only when you rebuild.

## NuGet.config

```xml
<configuration>
  <packageSources>
    <clear />
    <add key="nexus" value="https://nexus.example.com/repository/nuget-group/index.json" />
  </packageSources>
  <packageSourceCredentials>
    <nexus>
      <add key="Username" value="%NEXUS_USER%" />
      <add key="ClearTextPassword" value="%NEXUS_PASSWORD%" />
    </nexus>
  </packageSourceCredentials>
</configuration>
```

`<clear />` removes the public source. If you keep several sources, add `packageSourceMapping` so each name can come from one source only.

## In a container

Build with the SDK image, run with the runtime image:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY *.csproj packages.lock.json ./
RUN dotnet restore --locked-mode
COPY . .
RUN dotnet publish --no-restore -c Release -o /out

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /out .
USER $APP_UID
ENTRYPOINT ["dotnet", "Api.dll"]
```

ASP.NET images listen on port **8080**, not 80.

## Problem to fix

| Message | Cause | Fix |
|---|---|---|
| `You must install or update .NET to run this application` | Runtime missing or another version | `dotnet --list-runtimes`, or publish self-contained |
| `A compatible .NET SDK was not found` | `global.json` asks for an SDK that is missing | Install it, or relax `rollForward` |
| `NU1101` | Package not in any source | Check `NuGet.config` |
| `NU1301`, 401 | Source not reachable, or bad credentials | Check the variables |
| `NU1004` | The lock file is out of date | Run `dotnet restore`, commit the change |
| `NU1605` | Package downgrade | Add a direct reference to the higher version |
| `NU1901` to `NU1904` | Known vulnerability, low to critical | Upgrade. See [vulnerabilities.md](../devsecops/vulnerabilities.md) |
