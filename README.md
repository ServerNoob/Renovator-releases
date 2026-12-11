# Renovator

An uninstaller for Windows that cleans up everything an app leaves behind, and lets you undo it.

- Uninstall any app, including ones with a missing or broken uninstaller
- Finds leftover folders, registry settings, startup entries, services, shortcuts and scheduled tasks
- Shows how sure it is about each leftover, so you only remove what really belonged to the app
- Never touches Windows folders, shared folders or other apps' files
- Everything it removes is backed up for 30 days and can be restored in one click

## Download

1. Go to the [latest release](https://github.com/ServerNoob/Renovator-releases/releases/latest).
2. Under **Assets**, download `Renovator-<version>.zip` (not the `-update.zip`, which is what Renovator uses to update itself).
3. Right-click the zip, choose **Extract All**, and put the `Renovator` folder somewhere you own, like Documents.
4. Open `Renovator.exe`. It asks for administrator permission so it can remove apps installed for all users. If you say no, it can still remove apps installed just for you.

## Requirements

- Windows 10 or Windows 11, 64-bit
- [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0). Windows offers to install it the first time you open Renovator if it's missing.

## Updating

See what's new in each version in [CHANGELOG.md](CHANGELOG.md), or on the [releases page](https://github.com/ServerNoob/Renovator-releases/releases).

Renovator checks for new versions once a day and offers to install them. Click **Update now** and it restarts on the new version. To check now, click the version number in the top-right corner of the window.

## License

Renovator is free to use. See [LICENSE.txt](LICENSE.txt).

Found a problem? [Open an issue](https://github.com/ServerNoob/Renovator-releases/issues).
