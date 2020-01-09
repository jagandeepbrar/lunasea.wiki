# v0.3.2+1 (Beta)

### New

- `[Logger]` Implemented on-device logger
- `[Logger]` Ability to export logger data to filesystem
- `[Logger]` Ability to clear all logs
- `[Logger]` Wrap application in zone to capture fatal crash data
- `[Updates]` Check for new updates on launch
- `[-rr]` Ability to search automatically on adding new content

### Fixes

- `[State]` Safe-guarded setting states on unmounted widgets
- `[Calculations]` Safe-guarded some calculations to prevent dividing by zero 

### Tweaks

- `[-rr]` If release is rejected, clearer way to still download
- `[Tiles]` Added trailing arrow to signify the ability to view full text preview

---

# v0.3.1+1 (Beta)

### New

- Nothing

### Fixes
- `[FloatingActionButton]` Hides FloatingActionButtons in catalogue views so it does not overlap tile actions
- `[Radarr]` Faux-searchbar on releases tab now shows special characters
- `[Radarr]` Missing tab now shows all missing movies, including announced/preDB movies
- `[SABnzbd]` Correctly hide FABs when there is a connection error

### Tweaks
- `[Settings]` Host prompts now show tips on correctly entering host URL
- `[Settings]` Separated testing connection and saving configuration, which allows saving invalid configurations

---

# v0.3.0+1 (Beta)

### New
- `[Open Source]` LunaSea is now open-source!
- `[Backup/Restore]` Ability to backup/restore from filesystem
- `[Build]` Added a build script

### Fixes
- `[API]` Safe-guarded all API entry values
- `[DateTime]` Safe-guarded DateTime formatting

### Tweaks
- `[Home]` Summary tiles are now pressable
- `[Settings]` Added a link to the GitHub
- `[Settings]` Added a link to the subreddit
- `[Settings]` Split profiles & backup/restore
- `[Firebase]` Removed everything related to Firebase
- `[Firebase]` Removed authentication
- `[Firebase]` Removed cloud storage
- `[Firebase]` Removed cloud firestore
- `[Sentry]` Removed sentry error logging

---

# v0.2.0+1 (Beta)

### New
- `[Clients]` Support for SABnzbd
- `[Changelog]` Implemented a changelog

### Fixes
- `[Home]` Fixed quick links not expanding to fill display width
- `[Home]` Fixed services that had over 3 digits causing an overflow
- `[Lidarr]` Fixed some artists showing no albums
- `[Sonarr]` Fixed cases where some shows caused a crash
- `[Inputs]` Fixed input fields not allowing a blank string
- `[DateTime]` Fixed cases where datetime string couldn't be parsed
- `[System]` Fixed version checking consistency

### Tweaks
- `[Settings]` Removed feature requests, folded it into bug reports
- `[UI]` Reduced snackbar duration
- `[UI]` Tweaked snackbar design
- `[Pro]` Added message about the state of LunaSea Pro

---

# v0.1.5+1 (Beta)

### New
- `[UI]` Use iOS-styled scrollbar for lists
- `[Firebase]` Ability to delete Firebase backups

### Fixes
- `[Lidarr]` Fixed Lidarr missing search
- `[Profiles]` Fixed cases where deleting a profile could delete other profiles

### Tweaks
- `[UI]` Changed most buttons to floating action buttons (FABs)
- `[UI]` Titles are now left-aligned
- `[UI]` Updated colours

---

# v0.1.0+1 (Beta)

### New
- `[Automation]` Support for Lidarr
- `[Automation]` Support for Radarr
- `[Automation]` Support for Sonarr