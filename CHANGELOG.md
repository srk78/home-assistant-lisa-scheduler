# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.13.1] - 2026-12-10

### Changed

- The sidebar entry **Accommodatie bezetting** is now **Bezetting**.

## [0.13.0] - 2026-12-10

### Changed

- **Breaking:** `include_external_events` now only shows events outside the club venue (sports hall, away) in the sidebar panel. They no longer open windows, fire HA events or count in the sensors. Switch on the new `schedule_external_events` option to get that back.

### Added

- `schedule_external_events` option (default off): use events outside the club venue for automations and sensors. They are then shown in the panel too.

## [0.12.0] - 2026-12-10

### Added

- A **Zaal** filter in the sidebar panel that shows the matches and trainings in a sports hall, recognised by their location (for example `Korver, Sporthal`). It needs a schedule API that reads the LISA field schedule, and **Include events at external venues** switched on.

## [0.11.0] - 2026-12-10

### Changed

- The user interface is now in Dutch, whatever the Home Assistant language: the sidebar panel, entity names, setup and options screens, services and device triggers. The sidebar entry **LISA Schedule** is now **Accommodatie bezetting**. Entity IDs are unchanged.
- **Breaking:** the **Current Event** and **Next Event** sensors report `Geen` instead of `None` (and `Onbekende activiteit` instead of `Unknown event`). Update automations and templates that compare against the old values.

## [0.10.1] - 2026-11-05

### Fixed

- The sidebar panel's script URL now includes the integration version, so browsers and the mobile app load the new panel after an update instead of running a cached copy of the previous one (new features such as the club logos did not appear until the frontend cache was cleared).

## [0.10.0] - 2026-11-05

### Added

- Club logos for matches (`home_logo_url`, `away_logo_url`) and the image of club events (`image_url`), read from the schedule API (`homeLogoUrl`, `awayLogoUrl`, `imageUrl`; they require a schedule API version that sends them, and are empty otherwise). They are exposed as attributes of the **Current Event** and **Next Event** sensors and shown in the sidebar panel.

## [0.9.1] - 2026-11-04

### Removed

- The optional LISA Matches, LISA Trainings and LISA Events sidebar panels and their `panel_matches`, `panel_trainings` and `panel_events` options (added in 0.9.0). The main **LISA Schedule** panel, with its All/Matches/Trainings/Events filters, covers the same ground.
- The `next_event_index` option and the `event_index` attribute of the **Next Event** sensor (added in 0.9.0). A single sensor can only show one event, so the option added nothing; the sensor always shows the next upcoming event. Remove these keys from YAML configuration if you set them.

### Fixed

- Reloading the integration (for example after changing options) no longer registers the panel's static files and websocket command a second time.

## [0.9.0] - 2026-11-04

### Added

- `next_event_index` option (default `0`): which upcoming event the **Next Event** sensor shows. `0` is the first upcoming event, `1` the second. The sensor also exposes `event_index`.
- Optional sidebar panels for a single type: **LISA Matches** (`panel_matches`), **LISA Trainings** (`panel_trainings`) and **LISA Events** (`panel_events`). All are off by default and can be switched on in the integration options.

## [0.8.2] - 2026-11-04

### Fixed

- **Events Today** counted merged scheduling windows, so back-to-back or overlapping events counted as one. It now counts every match, training and club event today, with `matches`, `trainings`, `club_events` and `events` attributes.

## [0.8.1] - 2026-11-04

### Changed

- Dashboard snippets show the exact time with minutes for Next Window Start, Next Window End and Next Event Start (entities cards use `format: datetime`; Mushroom, chip and Markdown cards use templates) instead of a relative time such as "in 3 hours" or a raw timestamp.

## [0.8.0] - 2026-11-04

### Added

- **Next Event** sensor: the title of the next event that has not started yet, or `None`.

### Fixed

- **Current Event** reported the next upcoming event (or one still in its lead time) when nothing was running. It now shows the event in progress and `None` otherwise; its attributes describe that event.

## [0.7.1] - 2026-11-03

### Added

- `include_club_events` option (default `true`). Set it to `false` to keep club events out of scheduling: they open no windows and fire no bus events, but are still listed in the sidebar panel.

## [0.7.0] - 2026-11-03

### Added

- Club events from the schedule API (`type: "event"`: clinics, team dinners, tournaments) are now scheduled like matches and trainings, and listed in the sidebar panel under a new **Events** filter. The `event_types` option of the `lisa_scheduler/upcoming_events` websocket command accepts `event`. Club events open event windows and fire the same bus events as matches and trainings; the `event_type` in the payload is `event`, so automations can tell them apart.

### Fixed

- A schedule API snapshot containing club events was rejected as a whole with `Unsupported event type: event`.

## [0.6.0] - 2026-10-31

### Added
- **LISA Schedule** sidebar panel listing all upcoming matches and training sessions, with All/Matches/Trainings filter, backed by the `lisa_scheduler/upcoming_events` websocket command.
- Upcoming Events dashboard card snippet in the dashboard library.

## [0.2.0] - 2026-03-06

### Changed
- Integration is now a **general-purpose event scheduler**. It no longer controls any device directly. Instead it fires Home Assistant bus events on schedule transitions so automations can trigger any action (heating, lighting, screens, etc.).
- `pre_heat_hours` (hours) replaced by `pre_event_minutes` (minutes, 0–1440, default 120)
- `HeatingWindow` / `HeatingScheduler` renamed to `EventWindow` / `EventScheduler`
- Config entry title changed from "LISA Scheduler" to "LISA Scheduler"

### Added
- Four HA bus events fired on transitions:
  - `lisa_scheduler_window_started` — pre-event window opens; payload contains full window/event data
  - `lisa_scheduler_window_ended` — window closes (after event ends)
  - `lisa_scheduler_event_started` — actual event begins (after lead time)
  - `lisa_scheduler_event_ended` — event ends
- New binary sensor `ZHC Event Active` — true only during actual event time, distinct from the pre-event lead time
- New sensor `ZHC Next Event Start` — timestamp when the next actual event begins
- `EventWindow.event_start` tracks the earliest event start within a merged window, enabling the `event_active` distinction

### Removed
- Direct climate device control (`climate.turn_on`, `climate.set_temperature`, `climate.turn_off`)
- `climate_entity` configuration field
- `target_temperature` configuration field
- `cool_down_minutes` configuration field
- Binary sensor `ZHC Heating Active` (replaced by `ZHC Window Active` and `ZHC Event Active`)
- Sensors `ZHC Next Heating Start` and `ZHC Next Heating Stop` (replaced by `ZHC Next Window Start`, `ZHC Next Window End`, `ZHC Next Event Start`)

### Fixed
- `manifest.json` `name` was not updated from "LISA Scheduler" to "LISA Scheduler"
- `manifest.json` `version` was not bumped from `0.1.0` to `0.2.0`
- `manifest.json` still declared `"dependencies": ["climate"]` after direct climate control was removed
- `ConfigurableScraper` produced timezone-aware datetimes while the rest of the codebase used naive datetimes, causing `TypeError` on comparison
- `aiohttp.ClientSession` was created in a synchronous `__init__`; integration now uses HA's shared session via `async_get_clientsession`
- YAML import flow made an HTTP request and checked entity state at HA startup, causing import to fail on slow-loading systems
- `async_step_import` called `async_set_unique_id` twice on the same flow instance
- `_parse_row_to_event` clobbered event type and title on every matching cell instead of first-match
- `icalendar` package was used but not declared in `manifest.json` or `requirements_dev.txt`
- `aiohttp` unpinned from `==3.9.1` to `>=3.9.1` to resolve conflicts with Python 3.14 and current `homeassistant` package
- Incorrect `aiohttp` context-manager mock in tests caused tests to pass without actually exercising the scraper

### Breaking Changes
Upgrading from 0.1.0 requires manual steps:
1. Delete existing config entry and re-add the integration (the `climate_entity` field no longer exists)
2. Delete orphaned unavailable entities from Settings → Entities (`zhc_heating_active`, `zhc_next_heating_start`, `zhc_next_heating_stop`, `zhc_heating_minutes_today`, `zhc_total_heating_windows`)
3. Update any automations to use the new HA bus events or binary sensor names

## [0.1.0] - 2024-11-24

### Added
- Initial release
- HTML schedule scraping with flexible parser
- Heating schedule calculation with pre-heat and cool-down times
- Automatic climate device control (Plugwise SA support)
- UI configuration flow
- YAML configuration support
- Multiple sensors for schedule information:
  - Next heating start/stop times
  - Current event details
  - Events today count
  - Heating minutes today
  - Total heating windows
  - Last schedule update
- Binary sensors:
  - Heating active status
  - Scheduler enabled status
  - Manual override status
- Services:
  - Refresh schedule
  - Enable/disable scheduler
  - Set/clear manual override
- Dry run mode for testing
- Manual override capability
- Comprehensive documentation
- Unit and integration tests

### Known Issues
- Generic HTML parser may not work with all websites (customization may be needed)
- No support for multiple climate zones in a single integration instance

## [0.3.0] - 2026-03-09

### Changed
- Integration renamed from **LISA Scheduler** to **LISA Scheduler**
- HA bus event names renamed from `zhc_scheduler_*` to `lisa_scheduler_*` (breaking: update existing automations)
- Entities are now grouped under a single **LISA Scheduler** device per config entry
- Entity names no longer carry a hardcoded "LISA " prefix; the device name provides context

### Added
- `device_trigger.py` exposes all four transition events as named device triggers in the automation editor:
  - "Pre-event window opened"
  - "Pre-event window closed"
  - "Event started"
  - "Event ended"

### Breaking Changes
Upgrading from 0.2.0 requires updating any automations that listen to the old `zhc_scheduler_*` event names.

## [Unreleased]

### Planned Features
- `async_migrate_entry` for seamless upgrade from 0.1.0 (auto-converts `pre_heat_hours` → `pre_event_minutes`, removes obsolete keys, renames stored config entry title to "LISA Scheduler")
- Calendar integration for viewing the event schedule
- Multiple scraper instances / zone support
- HACS integration

