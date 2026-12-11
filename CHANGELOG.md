# Changelog

## 1.0

The first version of Renovator: uninstall apps and clean up everything they leave behind, with an undo for all of it.

**Uninstalling**
- Lists every installed app, including 32-bit and per-user apps, with icons, sizes and install dates
- Runs the app's own uninstaller and waits for every process it starts, including uninstallers that restart themselves from a temporary folder
- Quiet uninstall for apps that support it (Windows Installer, Inno Setup and others)
- Force remove for apps whose uninstaller is missing or broken
- Optional System Restore point before uninstalling

**Leftover cleanup**
- Checks 11 places apps leave things behind: program and data folders, the Start menu, registry settings, startup entries, services, firewall rules, file types and "Open with" entries, Windows caches, shortcuts, scheduled tasks and Windows Installer records
- Rates each leftover Safe, Likely or Review by how strong the evidence is. Review items start unticked
- Won't touch Windows folders, shared folders or folders that belong to another installed app

**Undo**
- Everything removed is backed up and can be restored from History for 30 days

**Updates**
- Renovator checks for new versions once a day and can update itself. Click the version number in the title bar to check now
