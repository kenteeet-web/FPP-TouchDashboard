# FPP Touch Dashboard

A touch-friendly Falcon Player (FPP) plugin for controlling show playback from a phone, tablet, or desktop.

## Screenshots

### Landscape

![Touch Dashboard in landscape layout](assets/screenshots/dashboard-landscape.png)

### Phone

![Touch Dashboard phone status screen](assets/screenshots/dashboard-phone-status.png) ![Touch Dashboard phone schedules screen](assets/screenshots/dashboard-phone-schedules.png)

![Touch Dashboard phone playlists screen](assets/screenshots/dashboard-phone-playlists.png) ![Touch Dashboard phone MultiSync screen](assets/screenshots/dashboard-phone-multisync.png)

![Touch Dashboard phone FPP settings screen](assets/screenshots/dashboard-phone-fpp-settings.png)

## Features

- Play the selected playlist, resume a paused playlist, pause, stop immediately, or stop gracefully.
- Skip to the next or previous playlist item.
- Adjust the FPP player volume.
- View the current playlist, sequence/song, and playback state; show elapsed and remaining time from the scheduled playlist's actual start to its effective stop time, plus separate song elapsed and remaining values below the song progress bar. Manually started playlists without scheduler timing show `--:--` for playlist time.
- View scheduler status, playlist start and hard-stop times, and the next scheduled playlist; extend an active scheduled playlist by a chosen number of minutes.
- Tap any playlist item in the status queue to start from it, including pause and command items; choose whether playback repeats with the Repeat checkbox.
- Use the full-width navigation below Player Status to switch the right pane between Status, Schedules, Playlists, MultiSync, and FPP Settings; on wider screens, the header, player status, navigation, and playback controls stay visible while the right pane scrolls.
- Browse playlists and their tracks, view compact MultiSync controller cards with one reachable IP per FPP system, and edit schedules with date pickers and holidays from FPP's selected locale.
- Show a visible loading indicator while schedules, playlists, or MultiSync controllers are being fetched.
- View and save Playback, Audio/Video, Input/Output, and User Interface settings from the FPP settings API.
- Choose Christmas lights, Halloween ghosts, or spring flowers for the seasonal header decoration.
- See the current schedule end time or the next scheduled start time in 24-hour or sunrise/sunset format.
- Responsive dark dashboard layout for touch screens, with playback controls first on portrait phones.

## Install

Install this repository as an FPP plugin using the FPP Plugin Manager's developer/repository install option, or clone it into the FPP plugins directory. The plugin adds **Touch Dashboard** to the FPP status menu and uses FPP's documented `wrap: 0` menu option to display the dashboard without FPP's surrounding header, menu, and footer.

## API

The dashboard calls the local FPP REST API on the same player:

- `GET /api/fppd/status` and `GET /api/playlists` for live state.
- `GET /api/playlist/{name}?mergeSubs=1` for the selected playlist.
- `GET /api/command/Start%20Playlist/{name}/{repeat}/false/false` to start the selected playlist and `GET /api/command/Start%20Playlist%20At%20Item/{name}/{item}/{repeat}/false/false` to jump to a playlist item; `GET /api/playlists/resume`, `/api/playlists/pause`, `/api/playlists/stop`, and `/api/playlists/stopgracefully` for other playback controls.
- `GET /api/command/Next%20Playlist%20Item` and `/api/command/Prev%20Playlist%20Item` to skip playlist items.
- `GET /api/command/Extend%20Schedule/{seconds}` to extend the active scheduled playlist.
- `POST /api/system/volume` for volume.
- `GET /api/schedule`, `POST /api/schedule`, and `POST /api/schedule/reload` for schedule management.
- `GET /api/fppd/multiSyncSystems` and `GET /api/system/status?type=FPP&ip[]=...` for MultiSync discovery and status.
- `GET /api/settings`, `GET /api/settings/{name}`, and `PUT /api/settings/{name}` for Playback, Audio/Video, Input/Output, and User Interface settings.

The playlist timer uses `scheduler.currentPlaylist.actualStartTime` and `actualEndTime` from `/api/fppd/status`; the song timer uses `time_elapsed` and `time_remaining` for the current sequence. The playlist timer displays `--:--` when FPP has no active scheduled-playlist timing.

The settings gear lets the user set a show name and the FPP IP address or URL used to open the dashboard. The show name appears as a link to the full FPP interface, opened in a new tab; if no show name is set, the title is **Falcon Player**. These settings are saved in the current browser's local storage. The address must match the page origin because FPP blocks cross-origin playback commands. The plugin does not use analytics or third-party telemetry.
