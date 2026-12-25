# Releasing

Create a GitHub release with a tag `vX.Y.Z`, or `vX.Y.Z-suffix` (for example `v3.3.0-beta.1`) with **Set as a pre-release** ticked. The tag is the version of every package; nothing has to be changed in the repository first.

[release.yml](./.github/workflows/release.yml) then checks the nuget.org login, builds and tests the solution, packs it, runs the `test/*.Tests.Integration.*` projects against the new packages and pushes them to nuget.org:

- `DragoAnt.Assertions`
- `DragoAnt.Assertions.Abstractions`
- `DragoAnt.Assertions.Serilog`
- `DragoAnt.Assertions.Serilog.Abstractions`
- `DragoAnt.Serilog.Sinks.InMemory`
- `DragoAnt.Serilog.Sinks.InMemory.Assertions`

If the push fails, re-run the failed jobs: a version that is already on nuget.org is skipped.

The one-time setup (environment `nuget`, Trusted Publishing policy, `NUGET_USER` secret) is described in [DragoAnt/.github](https://github.com/DragoAnt/.github#publishing-to-nugetorg).

## Local packages

`version.props` holds the version of local builds only; it is never published. To run the integration tests against local packages:

```sh
dotnet pack SerilogSinksInMemory.slnx -c Release -o packages
dotnet test -c Release --project test/Serilog.Sinks.InMemory.Assertions.Tests.Integration.Shouldly4
```

After a change, delete `packages` and the `9999.0.0-local` folders of these packages in the NuGet cache (`dotnet nuget locals global-packages --list`), or the old packages are tested again.
