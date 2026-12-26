# Changelog

## 1.1

Renovator no longer needs .NET, and cleanup and undo are more reliable.

**Nothing else to install**
- Renovator now runs on its own. You don't need the .NET Desktop Runtime anymore
- Backups made with version 1.0 can still be restored from History

**Safer cleanup and undo**
- Files that are in use are now backed up before they're set to be deleted at the next restart, so undo brings them back too
- Undoing before that restart also calls off the pending deletions
- If you untick something inside a folder or registry key, that folder or key is kept as well
- Folder links are never followed when moving files
- Registry values of unusual types are restored exactly as they were
- If a registry key can only be partly deleted, it is put back instead of being left half gone
- Restoring into a folder that exists again adds the missing files and never overwrites anything

**Fixes**
- Every service is listed when several share one program
- The optional System Restore point is now completed correctly
- Sizes no longer count files twice when a folder and its subfolder are both listed
- Backups can be restored from History without closing the "Done" screen first
- Buttons and lists work with the keyboard and with screen readers

**New**
- Click the version number to open About, which checks for updates
- Clear button in the search box, and arrow keys to move through the app list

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
