# Package Zignals with Djinn

The package contains the .NET solution, event routing library, sandbox and unit
tests.

Use Git, Python 3.9 or later and an x86-64 Linux host. From the project root,
fetch the [pinned Execute kit](https://github.com/exec-software/exec/tree/9b098a2906b07c1103a6d83a22af14e8c53c7604)
once into the user cache. For offline use, set `DJINN_KIT` to the absolute path
of a clean checkout at that revision and skip setup.

```sh
sh scripts/djinn.sh setup
sh scripts/djinn.sh inspect
sh scripts/djinn.sh check
sh scripts/djinn.sh package
```

The launcher verifies the kit before each action. Inspection and validation
scan the checkout. Packaging compares selected files with the Git index,
so stage intentional changes to those files first. Review the selection in
[`djinn.csharp-library-zignals.nildata`](../djinn.csharp-library-zignals.nildata). No application code runs during these steps.

Find the local archive at
`.execute/djinn-void/packages/csharp-library-zignals-v1.tar.gz`.
Its top directory is `csharp-library-zignals-v1/`. The command does not publish a release.

## Run project checks

Run these actions separately after provisioning the project dependencies.

- `sh scripts/djinn.sh build` runs `dotnet build Execute.Library.Signals.sln --no-restore`.
- `sh scripts/djinn.sh test` runs `dotnet test Execute.Library.Signals.sln --no-build`.

## Before distribution

Restore packages through the existing .NET workflow before invoking the build.

See the [packaging decision](adr/0001-djinn-source-package.md).
