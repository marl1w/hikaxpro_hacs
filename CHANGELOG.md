# Changelog

## Unreleased
- **fix** (from upstream v3.4.2, #217): with "Use code for arming" enabled,
  Home Assistant now asks for the code when arming (home, away and vacation),
  and a wrong or missing code — arming or disarming — raises a translated
  "The entered code is not valid" error instead of silently doing nothing.
  Upstream's translation fixes are included; options keep being applied by
  the fork's existing update listener.
- **feat**: relays follow the panel's output configuration. A relay whose
  scenarios include `manual` stays a switch; any other relay (e.g. a siren
  driven by alarm / disarm / clear alarm) is exposed as a read-only
  `binary_sensor` and can no longer be switched from Home Assistant, and the
  switch an older release created for it is removed. Firmware that does not
  report `scenarioType` keeps the switch. Changing the scenarios on the panel
  takes effect on the next reload of the integration.
- **fix**: the binary sensor and sensor platforms failed to set up when an
  entity had no name of its own (a debug log joined entity names).
- **fix**: an open `Non-Alarm` zone blocked arming from Home Assistant. Such a
  zone takes no part in arming on the panel, but the readiness check counted
  it as a fault that could not be auto-bypassed (only `Instant` zones can), so
  `ready_to_arm_*` went off and every HA arm was refused with
  `hikvision_axpro_arming_blocked`. Non-Alarm zones are now skipped: they never
  block and never get bypassed.

## v3.5.0
- **feat**: the poll is split into two tiers. The configured scan interval now
  covers only the area and zone status (2 requests); peripherals (exDevStatus)
  and host diagnostics (host, AC power, batteries; 4 requests) are polled every
  60 seconds, or every scan interval when that is longer, and right after a
  relay, siren or one-key alarm command. A short scan interval (2–3 s, needed
  to catch ~2 s PIR triggers) now costs a third of the requests it did. A
  failing peripheral poll keeps the previous state and no longer fails the
  zone and area update.
- **feat**: an alarm, or an arm/disarm made on the keypad or app, re-reads
  sirens and relays on the same poll that sees the area change, instead of up
  to a minute later.
- **fix**: arming or disarming from Home Assistant fetched the status twice
  (a direct fetch, then a debounced refresh); it is now a single refresh that
  updates the entities immediately.
- **fix**: restoring a bypassed zone works on firmware that only answers
  `PUT /ISAPI/SecurityCP/control/bypassRecover/<id>` (DS-PWA64-L-WE V1.3.1,
  build 251113), which rejects the classic `Recoverbypass` path with
  404 notSupport while still advertising `isSptBypassRecover`. Both paths are
  tried and the one the panel accepts is remembered; a later 404 from it is
  reported as a refusal, not as missing firmware support.
- **fix**: the same firmware refuses any bypass restore on an armed area with
  400 `subStatusCode: armedStatus` (verified on the panel). That refusal is now
  recognised: the zone is left bypassed until disarm after a single attempt,
  logged at info, instead of retrying on every poll for the whole armed period
  (6474 warnings in one night). The disarm cleanup restores it.
- **fix**: any other refused re-enable backs off (1 minute, doubling up to 15)
  instead of retrying on every poll, and warns only on the first failure.
- **feat**: managed zone bypass workflow. Which zones may be auto-bypassed is
  now chosen on the integration itself (**Configure**): one zone picker per
  arming mode, shown for the modes that have auto-bypass enabled. Each zone
  exposes a read-only `binary_sensor` per mode reporting whether it is set as
  bypassable, replacing the former per-zone switch.
- **feat**: the arming flow re-reads zone states from the panel, bypasses the
  selected faulted zones, aborts with the offending zone list otherwise, and
  rolls back on a partial failure. Bypasses applied by the integration are
  tracked across restarts, removed once a zone recovers while armed, cleaned
  up on disarm, and reconciled when removed on the panel side.
- **fix**: the zone picker only offers zones that can really be bypassed — a zone
  whose type is not eligible, or whose panel-side "forbid bypass on arming" is on,
  is left out instead of being offered and then silently ignored.
- **feat**: the first options page now reads "Next" instead of "Submit" when a
  zone-picker page follows, and says so in its description.
- **feat**: `unbypass_zone` and `clear_all_bypasses` services, per-mode
  `ready_to_arm` sensors, vacation arming, and `bypass_applied` /
  `bypass_removed` / `arming_blocked` events.
- **feat**: `arm_away_with_bypass` / `arm_home_with_bypass` now really force
  the bypass flow for that call, instead of silently doing a plain arm.
- **chore**: the bypass store keeps only what it must — the bypasses this
  integration applied. An unreadable or unexpected store file is discarded
  instead of failing the setup, since the reconciliation rebuilds it.
- **chore**: rework ID generation. Entity IDs are now
  `<device>_z<zone>_<name>_<compact mac>`
  (`binary_sensor.ingresso_z1_tamper_a4d5c26bb859`), derived from the entity's own
  `unique_id`. The MAC stays one compact token instead of being split into six
  (`a4_d5_c2_...`), so an underscore only ever separates two distinct pieces of
  information. The id is unique by construction, so two panels carrying zones with
  the same name no longer collide and Home Assistant never appends a `_2` suffix;
  a zone number is written `z1` and the MAC always closes the id, so nothing in an
  ID can be mistaken for such a suffix. Only numbers that really are zones are
  marked — a hub battery or relay keeps its own plain number.
- **chore**: key `unique_id` off the compact panel MAC (`a4d5c26bb859-tamper-1`)
  instead of the panel's `deviceName`, which the user can change on the panel and
  which is not unique across two panels — with two panels it silently dropped one
  panel's entities. Subsystem panels gain the missing separator
  (`subsys-<mac>-<area>`).
- **chore**: migrate existing installations in place — legacy unique IDs, in both
  the `deviceName` and the colon-MAC form, are re-keyed on the same registry rows,
  so custom names, hand-picked entity IDs, history and automations all survive.
  Entity IDs are only rewritten when they are no longer valid object IDs.

## v3.4.4
- **fix**: accept `accessModuleType` `eightWiredZone` from DS-PM1-I8O2-WE expanders (#220)

## v3.4.3
- **fix**: retry setup when the panel is temporarily unreachable through requests

## v3.4.2
- **fix**: ask for the code when arming if "Use code for arming" is enabled (`code_arm_required` was hard-coded to `False`) (#217)
- **fix**: a wrong code now raises a translated `ServiceValidationError` instead of silently doing nothing
- **fix**: apply options right after saving them (the entry was never reloaded: `update_listener` was defined but not registered)
- **fix**: add missing translations (auto-bypass option, options-flow host / errors, invalid code error) for all languages and fix inconsistent wording in existing translations

## v3.4.1
- **fix**: bump `hikaxpro` to 2.3.1 — stop unbounded 401 reconnect recursion / null-safe session login / Set-Cookie parsing (#212)

## v3.4.0
- **feat**: PIR / motion detector zones expose `binary_sensor` Motion (`device_class: motion`) from zone status `trigger` (#170)

## v3.3.2
- **feat**: one-key / panic alarm via `HostControlCap.isSptOneKeyAlarmCtrl` — service `one_key_alarm`, panel buttons when supported (#160, #164)
- **feat**: load `HostControlCap` at setup; hide per-siren control switches when `isSptSirenCtrl` is false

## v3.3.1
- **fix**: accept `relatedKeypadNo` as a list (RS485 R3 wireless zones) and `accessModuleType` `RS485R3WirelessRecv` #203

## v3.2.0
- **fix**: use `_attr_device_class` so temperature unit conversion works (#139)
- **fix**: relay ON/OFF state from exDevStatus string status (#195)
- **fix**: register battery-low binary and charge diagnostic sensors (#181, #197)
- **fix**: avoid reading unset `_attr_device_class` on peripheral/siren status sensors (HA Entity CachedProperties crash)
- **feat**: siren / keypad / repeater / extension entities from exDevStatus (#33, #178, #14, #36)
- **feat**: host / AC power / hub battery diagnostics (#14, #181)
- **feat**: opt-in auto-bypass and arm-with-bypass services (#176, #97)
- **feat**: capability-gated local siren control (#44, #160)
- **docs**: alertStream research notes (`docs/ALERTSTREAM_RESEARCH.md`) (#143)

## v3.1.1
- **fix**: slugify entity IDs and migrate invalid registry entries for HA 2026.x (#190, #194)
- **fix**: pass device registry `model` as a string (never `DetectorType`) (#198)
- **fix**: drop redundant `requests` requirement from manifest (#200)

## v3.1.0
- **feat**: HA 2025.12 compliance #162

## v3.0.0
BREAKING CHANGE: Binary sensors!! Correct separation and initialization of binary sensors. 
Old entities can be removed via "Action / service" -> `hikvision_axpro.purge`.
Can break automations, dashboards or anything connected to "binary sensors" as:
- magnet
- magnet shock
- magnet open
- magnet tilt
- tamper
- bypass
- armed
- alarm
- stay away
- is via repeater
- battery low


BREAKING CHANGE: subsystem IDs are changing due conflict of multi "instance" conflict 
Can break automations, dashboards or anything connected to "SubSystems IDs"


----

- **feat**: Purge admin service - for removing invalid sensors registered previously as sensors #91
- **feat**: Binary sensors migrated from sensors #91
- **feat**: add Wireless heat Detector #14
- **fix**: HA 2025.5 compliance #159
- **fix**: detector type missing "MotionSensor" #149
- **fix**: alarm_state instead of state for AlarmControlPanelEntities #137
- **fix**: battery device class attribute missing #145
- **fix**: translations strings.json  
- **doc**: README, FAQ about arming and installer user
- **fix**: deprecation warnings for alarm states @uvera #136 #137
- **fix**: subsystem - duplicate IDs  
- **chore**: remove Deprecated option to use internal API lib

## v2.3.0
- **feat**: implementation of "X-Userlevel" header to prevent "installer account" conflict #108 #132

## v2.2.2
- **fix**: Sensor magnet sensors type classes change to `SAFETY` to match documentation and remove unused entity descriptions #133

## v2.2.1
- **fix**: Magnet shock status error #131

## v2.2.0
- **fix**: magnet presence value
- **fix**: limit magnets sensors to be present only when system is sending presence value
- **feat**: show detector type if model is missing
- **feat**: low battery binary sensor
 
## v2.1.6
- **fix**: adding sensors during initialisation

## v2.1.5
- **fix**: version display fix `v2.1.5` #121

## v2.1.4
- **fix**: crash on parsing `related_pircam` #120

## v2.1.3
- **fix**: compatibility with 2024.6.x #118

## v2.1.2
- **fix**: add `wirelessDoublePIRDetector` #114

## v2.1.1
- **fix**: `Zone`, `AMMode` model parse #94

## v2.1.0
- **feat**: hikaxpro update to 2.2.0 #56

## v2.0.3
- **fix**: invalid missing model number for `Wireless CO Detector` #14

## v2.0.2
- **fix**: add missing model name `Wireless CO Detector` #14

## v2.0.1
- **fix**: undocumented accessModuleType `transmitter` #55

## v2.0.0

> From version 2.0.0 configuration option "AXHub" is no more needed, currently being kept for later internal debug purposes.
> Should not be used until told for debug.

- **refactor**: use native attrs
- **feat**: loading of devices from configuration
- **fix**: add missing "Wireless Dual-Tech Detector" 
- **fix**: area initialization + updates 
- **fix**: missing detectorType
- **fix**: Separate Area Arm/Disarm 
- **fix**: a lot models fixes
- **fix**: AXHub internal lib
- **fix**: runtime errors unknown types fixes 
- **fix**: runtime errors, missing enum values

## v1.3.1
- **fix**: (AX Hub) Arm / disarm + code support #31

## v1.3.0
- **feat**: add Status sensor entity #35

## v1.2.0
- **feat**: AX Hub - final support, debug, arm/disarm #31

## v1.1.2
- **fix**: AX Hub models `Zones` #31

## v1.1.1
- **fix**: AX Hub models `Zones` and `SubSys` #31

## v1.1.0
- **feat**: AX Hub support #31

## v1.0.6
- **fix**: AX Hub session cookie #31
- **fix**: AX Hub connect logging #31

## v1.0.5
- **fix**: AX Hub connect logging #31
- **fix**: AX Hub connect URL encoding #31

## v1.0.4
- **fix**: Session Capabilities AX Hub call with auth #31
- **chore**: convert CRLF to LF
- **chore**: gitignore
- **chore**: test runner and test requirements

## v1.0.3
- **fix**: areas arming/disarming and updates #32

## v1.0.2
- **fix**: safe get session data for AXHub #31

## v1.0.1
- **fix**: more logging for AXHub #31

## v1.0.0
- **BREAKING CHANGE**: icons and correct state of magnets - invert state of magnets to match presence #27
- **feat**: add internal API lib - `AXHub` #31
- **fix**: missing undocumented `AccessModuleType` `inputMainZone` #14
- **chore**: Update `README.md`

## v0.10.0
- **feat**: implementation of multiple areas
  - subsystem arm/disarm
  - opt-in using subsystems
  - README.md update

## v0.9.2
- **fix**: remove logging debug

## v0.9.1
- **fix**: missing state of `Arming`

## v0.9.0
- **feat**: add `Wireless Smoke Detector`

## v0.8.2
- **fix**: Zone model init mixup
- **fix**: python deprecations

## v0.8.1
- **fix**: not requiring optional params of Zone

## v0.8.0
- **feat**: add sensors `entity description`

## v0.7.0
- **feat**: add more sensor types
- **feat**: add `Wireless Magnet Shock Detector`

## v0.6.4
- **fix**: add missing `AccessModuleType`
- **fix**: crash on parsing enums

## v0.6.3
- **fix**: add missing services.yaml
- **fix**: manifest.json order, dependencies, issue tracker

## v0.6.2
- **fix**: sensor.py typo

## v0.6.1
- **fix**: invalid info provided by sensors

## v0.6.0
- **feat**: add detail info `Armed`, `Alarm`, `Stay away`, `Is via repeater`

## v0.5.2
- **fix**: missing slim magnetic contact sensor init

## v0.5.1
- **fix**: manifest version
- **fix**: invalid status attribute

## v0.5.0
- **feat**: add lang `sl` @DejanBukovec
- **feat**: add lang `cs`
- **feat**: add detail info `Battery`, `Signal`, `Tamper`, `Bypass`
- **feat**: add `Slim Magnetic Contact`, `Wireless PIR CAM Detector` support
- **fix**: init of platform

## v0.4.1
- **fix**: missing await in init
- **fix**: type conversion safety
- **fix**: add missing zone type `Delay`

## v0.4.0
- **feat**: added sensors loading
- **feat**: added support for temperatures of sensors
- **feat**: added support for magnetic sensors
- **feat**: added support for humidity sensors
- **fix**: multiple instances support
- **fix**: load of name and model of system
