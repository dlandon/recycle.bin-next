# Changelog

The **Next** series continues development of the plugin by the original author and focuses on ongoing maintenance, reliability improvements, and compatibility with current Unraid releases.

Development of the plugin will continue with ongoing fixes, enhancements, and maintenance improvements.

## 2026.12.18

### Fixes and Improvements

- Prevent the Unraid progress indicator from remaining active while trash sizes are calculated in the background during startup.
- Disable Reload, Remove Aged Files, and Empty All Trash while inotify watches are being established.
- Automatically clear trash removal confirmations when Recycle Bin stops or watch setup begins to prevent unintended file removal.
- Disable Run Selected Check while inotify watches are being established, preserving the selected troubleshooting check.

## 2026.12.16

### Fixes and Improvements

- Automatically update service status, inotify watch setup status, and controls across all tabs.
- Correct directory exclusion handling and restore share-specific exclusions for SMB and Unassigned Devices shares.
- Improve recycle-delete safety and ensure consistent aged-file removal while preserving original file modification times.
- Correct the display of filenames containing HTML special characters.
- Consolidate Deleted and Removed file log processing and filtering.
- Update Help and troubleshooting information across all tabs.

## 2026.12.13

### Fixes and Improvements

- Keep watch setup messages out of the inotify error file to preserve the last actual error for troubleshooting.
- Log when Recycle Bin begins setting up inotify watches and when all recursive watches are established.

## 2026.11.29

### Fixes and Improvements

- Keep the Exclude Shares dropdown usable after refreshing a log tab and returning to Settings.
- Load default settings on fresh installs using `parse_plugin_cfg`.
- Remove the SMB veto for `.Recycle.Bin` so Samba can refresh file access times when recycling files. This prevents newly recycled files with old access times from being purged immediately. Folder visibility follows Unraid’s **Hide “dot” files** setting.
- Report failures from manual and scheduled aged-file purges. Protect the purge PID file with the operation lock.
- Validate targets when emptying the full recycle bin or an individual share’s bin. Skip bins containing nested mounts, report deletion failures, and remove hidden entries and dangling symlinks while preserving the recycle bin directory.
- Serialize startup, shutdown, and reload operations. Check array and SMB state on every startup path and prevent background inotify processes from holding reload locks.
- Build the shared recycle bin list even when logging is disabled. Use the same list for inotify monitoring, trash sizing, and recycle-delete to eliminate the duplicate watch list.

## 2026.11.20

### Improved

- Select exported SMB shares to exclude using a dropwown checklist.
- Use **Additional Exclusion Patterns** for case-insensitive partial matches, Unassigned Devices shares, and custom SMB shares.
- Limit recursive monitoring to configured Recycle Bin folders, including those on mounted Unassigned Devices.
- Clarify that excluded shares are omitted from the Shares tab and their existing recycled files remain on disk.

### Fixed

- Apply Samba configuration when all shares are excluded. Activity logging stays idle until an eligible share becomes available.
- Report unexpected inotify termination with its original exit status.

## 2026.11.03

- Improve installation validation, extraction failure handling, and bundle cleanup.
- Improve startup and shutdown coordination, preventing updates or removal after a failed shutdown.
- Replace `at` scheduling with direct delayed startup.

## 2026.09.08

This release improves Recycle Bin reliability and inotify logging process management.

### Fixes
- Improved Recycle Bin logging startup, shutdown, and restart reliability during configuration changes and rapid stop/start operations.
- Improved inotify process management to prevent stale or duplicate logging processes and provide better startup failure detection and reporting.
- Added timeout handling to prevent Recycle Bin operations from waiting indefinitely for background tasks.
- Improved locking to prevent conflicts between Recycle Bin empty and aged-file removal operations.
- Improved startup error handling when Recycle Bin configuration fails.
- Removed automatic adjustment of the system inotify watch limit. Recycle Bin now uses the system-configured limit and reports when insufficient watches are available so the user can adjust the setting as needed.
- Reorganized common Recycle Bin code to use `lib.php`.

### Changes
- Added a notice clarifying that the Dynamix Recycle Bin is separate from the SMB Recycle Bin.

## 2026.07.24

### New Feature
- Added a powerful log filter to both **Deleted** and **Removed** logs.
  - Filter using one or more comma-separated search terms.
  - Prefix a term with `!` to exclude matching entries.
  - Supports `*` and `?` wildcards.
  - Filter settings are remembered between sessions.

## 2026.07.13

### Fixes
- Improved the Recycle Bin reload process by queuing and debouncing reload requests, making configuration updates more efficient and reliable.
- Prevented reload requests from being processed while the Recycle Bin service is stopped.

### Improvements
- Added support for the Custom SMB Shares plugin. Custom SMB Shares automatically use the recycle bin of their parent Unraid user share, providing recycle bin support without creating nested recycle bins.

## 2026.06.12

### Fixes
- Fixed an issue that could cause unsupported network shares to be included in Recycle Bin monitoring under certain configurations.
- Improved reliability during system shutdowns to prevent Recycle Bin monitoring from stopping unexpectedly.

### Improvements
- Added additional logging to provide better visibility into Recycle Bin activity and make troubleshooting easier.

## 2026.05.15

### Fixes
- Disk shares incorrectly added to Recycle Bin and share size calculations broken when they are added.

## 2026.05.10

### Fixes
- Fixes to recycle-delete to work on the CWD and trigger inotify for File Activity and Recycle Bin.

## 2026.05.03

### Fixes
- Boot up generating an error and double start of the recycle bin.

### Enhancements
- Add command 'recycle-delete' to delete files to a Recycle Bin share from the command line

## 2026.03.27

Initial release of the **Next** series maintained by the original author.

The focus of this release is reliability, stability, and improved operational behavior...

Several issues reported by users in previous versions have been addressed, including improvements to inotify monitoring, recycle bin logging, trash size calculations, and share handling.

Additional work has been done to reduce unnecessary Samba restarts, improve compatibility with recent Unraid UI changes, and enhance diagnostics to make troubleshooting easier.

### Major Improvements
- Significant reliability improvements to recycle bin handling and monitoring
- Refactored inotify event processing and logging for improved stability
- Improved trash size calculations and performance
- Reduced unnecessary service restarts to minimize Samba disruptions
- Improved compatibility with Unraid 7.x responsive UI changes

### Fixes
- Resolved multiple issues affecting recycle bin operation across shares
- Corrected inotify startup, shutdown, and error handling behavior
- Fixed several UI layout and responsiveness issues
- Addressed problems with recycle bin operation on special shares and devices
- Corrected several edge cases that could cause Samba instability

### Enhancements
- Added improved logging and diagnostics for troubleshooting
- Added recycle bin status indicators and monitoring improvements
- Added troubleshooting tools to help verify recycle bin operation
- Added smarter handling of Unassigned Devices shares
- Improved share detection and sorting behavior

### Operational Improvements
- Reduced logging noise and improved log clarity
- Limited inotify monitoring scope to `.Recycle.Bin` for better performance
- Improved configuration validation and safety checks

### Notes
- Minimum supported Unraid version is now **6.12**
- This release resumes active development of the plugin
- Detailed technical changes are documented in the GitHub release notes
