# FRC-Rebuilt-Scouting
An offline-first HTML/JavaScript scouting application for the 2026 FRC REBUILT game. Designed for teams using multiple tablets with unreliable or no internet access, this app supports match scouting, pit scouting, TBA-assisted schedule import, automatic backups, multi-device data merging, and alliance pick list generation.

### Technology Stack

* HTML, CSS, and vanilla JavaScript

* Browser localStorage for persistence

* JSON file import/export for synchronization

* Optional TBA API usage (schedule, teams, stats)

* No backend or server required

Code Structure
```
  .
├── index.html        # Single-file scouting application
├── README.md         # Project documentation
└── assets/           # Optional icons or screenshots

```
The app is intentionally distributed as a single HTML file to simplify deployment and reduce failure points at competitions.

### Getting Started

1. Clone or Download
   
 ```
git clone [https://github.com/YOUR_TEAM/frc-2026-rebuilt-scouting.git]

```
Alternatively, download the ZIP archive and extract it locally.

2. Open the Application

* Open index.html in a modern browser:

* Chrome or Edge on Android tablets (recommended)

* Safari on iPad (supported with some limitations)

* Chromebook or laptop (recommended for the master device)

* Do not use Incognito or Private Browsing mode, as localStorage will not persist.

### Pick List Logic Overview

Pick list rankings are based on a weighted combination of observed performance metrics.

Positive factors include:

  * Effective fuel scoring

  * Tower scoring contribution

  * Driver skill and speed

  * Defensive effectiveness

  * Consistency across matches

Negative factors include:

  * Waste fuel

  * Penalties

  * Breakdowns

Rule risk
Scores are normalized across teams and combined using configurable weights.
Manual bump and DNP flags always override computed rankings.

### Persistence and Backups
#### localStorage

Data persists across page refreshes, browser restarts, and offline use

Storage is isolated per browser and device

Data is removed only if the user clears site storage or uses private browsing

#### Automatic File Backups

A JSON backup file is downloaded after every match save

Files are stored in the device’s default Downloads or Files location

Backup files are portable and used for merging and recovery

Example filename:

```
rebuild_scout_2025mitry_M1_T5555_20260116T142056.json
```

#### Importing TBA Data (Before Competition)

From the Data tab:

  * Enter the TBA event key (for example, 2026miket)

  * Import the team list
    ```
    /event/{event_key}/teams/simple -- TBA API endpoint
    ```

  * Import the match schedule
    This uses the TBA Developer API endpoint:
    ```
    /event/{event_key}/matches/simple
    ```

  * Optionally import TBA OPR and rankings for comparison

The application does not depend on TBA data to function; imports are optional and used only for convenience and context.
