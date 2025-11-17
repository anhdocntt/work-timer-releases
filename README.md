# Work Timer Releases

This repository only hosts official builds of the WorkTimer WPF application. The source code lives in a private repository; this public repo is where GitHub Actions publishes new releases automatically whenever a fresh version is merged into `master`.

## What’s inside?

- **Releases**: each tag `vX.Y.Z` corresponds to one WorkTimer build.
- **Assets**: every release ships with `WorkTimer.zip` (or another installer) that the desktop app downloads when users click “Check for Updates” in Settings.

## Release workflow

1. In the private repo:
   - Update `FileVersion` in `src/WorkTimer.WpfApp/WorkTimer.WpfApp.csproj`.
   - Merge/push into the `master` branch.
2. GitHub Actions builds, publishes, and uploads `WorkTimer.zip` to a new release in this public repo.
3. End users open WorkTimer → Settings → “Check for Updates” to fetch the newest build.

## Contact

- Owner: `@anhdocntt`
- For questions or bugs about the app itself, please use the private repository or internal support channels.