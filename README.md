<p align="center"><img src="images/icon.png" width="96" alt="Renovator icon"></p>
<h1 align="center">Renovator</h1>
<p align="center">Uninstalls Windows apps and cleans up what they leave behind. You can undo the cleanup.</p>

<p align="center"><img src="images/hero.png" width="900" alt="Leftovers found after uninstalling an app, each marked Safe, Likely or Review"></p>

## What it does

**Finds what uninstallers miss.** Renovator runs the app's own uninstaller, then looks for leftover folders, settings, startup entries, services, shortcuts and scheduled tasks. Each one says why it was found and how sure Renovator is. Anything doubtful starts unticked, and nothing is removed until you say so.

**Removes apps that won't uninstall.** If the uninstaller is missing or broken, Force remove finds the app's files and settings so you can clear them out.

<img src="images/apps.png" width="800" alt="The list of installed apps, with one app's details and the Uninstall button">

**Lets you change your mind.** The leftovers it removes are backed up for 30 days, and you can put them back from History. This doesn't bring back what the app's own uninstaller deleted.

<img src="images/history.png" width="800" alt="Past cleanups, each with a Restore button">

## Download

1. Go to the [latest release](https://github.com/ServerNoob/Renovator-releases/releases/latest) and download `Renovator-<version>.zip` (not the `-update.zip`).
2. Right-click the zip, choose **Extract All**, and put the `Renovator` folder somewhere you own, like Documents.
3. Open `Renovator.exe`.

Works on Windows 10 and 11, 64-bit. There's nothing else to install.

## Good to know

- Windows may show a blue "Windows protected your PC" screen the first time, because Renovator isn't signed. Choose **More info**, then **Run anyway**.
- It asks for administrator permission so it can remove apps installed for all users. If you say no, it can still remove apps installed just for you.
- Backups take up space until they expire or you delete them in History.
- Renovator doesn't send anything about you or your apps. It only contacts GitHub, once a day, to check for a new version.

[What's new](CHANGELOG.md) · [License](LICENSE.txt): free to use, also at work · [Report a problem](https://github.com/ServerNoob/Renovator-releases/issues)
