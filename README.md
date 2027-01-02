# NobaraUI

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
  <img alt="NobaraUI" src="assets/logo-light.png" width="280">
</picture>

This repository is for NobaraUI, the game user interface of
[Nobara](https://github.com/NobaraEngine/nobara.engine), a modular voxel game engine.

## Status

The repository has its build and its checks. It holds no module yet.

## Building

Requirements: Git, the .NET SDK pinned in `global.json`, and a clone of the
engine in a folder named `nobara`, next to this one.

```sh
git clone https://github.com/NobaraEngine/nobara.engine.git ../nobara
dotnet pack ../nobara/tools/Nobara.Sdk -c Release -o ../nobara/artifacts/packages
dotnet run --project ../nobara/tools/Nobara.Cli -- generate
dotnet build NobaraUI.slnx
```

[AGENTS.md](AGENTS.md) lists the tests and the other checks.

## Contributions

Outside contributions are not accepted. The repository is public to be read.

## License

[Mozilla Public License 2.0](LICENSE).

The license grants no right to the Nobara name or logo.
