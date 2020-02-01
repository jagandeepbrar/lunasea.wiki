# v1.0.0 (33)

### New

- `[-rr]` When adding new content, checks if content is already in your library
- `[-rr]` Ability to sort catalogue by size of alphabetical
- `[Settings]` Ability to rename a profile
- `[SAB/NZBGet]` Ability to pause the queue for some amount of time
- `[NZBGet]` Ability to filter out successful history entries

### Fixes

- `[Radarr]` Fetching quality profiles could fail
- `[SAB/NZBGet]` Percentage calculation could fail causing a grey screen
- `[SAB/NZBGet]` Connection error now cancels timer until manual refresh (cleaner logs)

### Tweaks

- `[Build]` Adjusted how build number is presented
- `[Sonarr]` Now shows size on disk on catalogue page
- `[Lidarr]` Now shows size on disk on catalogue page
- `[Settings]` Successful connection test now also triggers save
- `[Settings]` Save button is now more obvious/clear
- `[Settings]` Adjusted and added more tips when adding hosts

---

# v0.4.1+1

### New

- `[App Store]` Now available on the App Store!

### Fixes

- `[Radarr]` Fetching catalogue and missing entries could fail
- `[Permissions]` Disabled a lot of uselessly activated permissions

### Tweaks

- `[Settings]` Removed the ability to check for updates within LunaSea
- `[Radarr]` Removed faux-search bar from releases tab

---

# v0.4.0+1

### New

- `[Client]` Support for NZBGet
- `[Links]` Open links in support apps (if applicable)
- `[Radarr]` Ability to trigger automatic search for movies

### Fixes

- `[Profiles]` Deleting profiles wouldn't delete stored configuration associated with it
- `[Radarr]` Releases tab for movie now scrolls correctly with navigation bar

### Tweaks

- `[TextField]` Keyboard action buttons now trigger associated action
- `[Settings]` Obfuscated API key/password text in lists

---

# v0.3.2+1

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

# v0.3.1+1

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

# v0.3.0+1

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

# v0.2.0+1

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

# v0.1.5+1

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

# v0.1.0+1

### New
- `[Automation]` Support for Lidarr
- `[Automation]` Support for Radarr
- `[Automation]` Support for Sonarr