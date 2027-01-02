---
description: What changed in each version.
---

# Changelog

## zkd_megaphone

### 1.2.0

- First release

## zkd_core

### 1.0.0

- First release

## zkd_interact

### 1.5.1

- The server console shows its version on start, and tells you when there is an update

### 1.5.0

- New config screen: `/zkd_interact:config` changes every setting in game. It needs the `zkd_interact.admin` permission
- Departments editor: add departments, vehicles, uniforms, loadouts and stations in game
- Settings are live as soon as you save. Officers stay on duty when their department is moved or edited
- The page is now one file, `web/index.html`. The logo moved to `web/images/`

### 1.4.0

- New setting: `Config.PoliceUseFireTools` gives police the Fire and EMS page and its tools. Off by default
- Fixed the menu's **Drag** choosing a nearby player who wasn't cuffed or down when used by fire and EMS

### 1.3.0

- Pick up props and spike strips with `ox_target` or `qb-target`
- Spike strips: lay up to three in a line with `R`. Each officer can have one line out at a time
- Panic and backup now show an alert on screen, with `G` to set a waypoint
- The officer who sends an alert now sees it too, with how many people it went to
- Fixed alerts not reaching anyone when `Config.Duty.required` is `false`
- New settings: `Config.Spikes.length`, `Config.Alerts.showFor` and `Config.Keys.respond`

### 1.2.2

- Vehicle actions now skip vehicles that only exist on one player's game

### 1.2.1

- AI drivers now try to steer around placed props. Turn it off with `trafficAvoids` in `Config.Props`

### 1.2.0

- Props: `E` is now Spawn & Duplicate, and `R` places just one

### 1.1.0

- Added menu sounds, with a volume setting for each player

### 1.0.0

- First release

## zkd_hud

### 1.4.1

- The server console shows its version on start, and tells you when there is an update

### 1.4.0

- New config screen: `/zkd_hud:config` changes the server's settings in game. HUD admins can already use it
- Most settings are live as soon as you save. Players who are editing their layout aren't interrupted
- The page is now one file, `web/index.html`. The logo moved to `web/images/`

### 1.3.0

- Added support for Nat2K15's framework V2: departments, AOP, priority and peacetime
- New default layout

### 1.2.1

- The vehicle panel now uses the arrow keys and Enter
- Fixed `F7` not closing the vehicle panel

## zkd_radio

### 1.5.1

- The server console shows its version on start, and tells you when there is an update

### 1.5.0

- New config screen: `/zkd_radio:config` changes every setting in game, including the talk animation list. It needs the `zkd_radio.admin` permission
- Settings are live as soon as you save. Players are taken off a frequency when it becomes restricted and they can't use it
- Turn restricted frequencies and talkover protection on or off without clearing their range
- Fixed `Config.MaxName`, `Config.MaxCallsign` and `Config.Beeps.step` not changing the radio's settings page
- The page is now one file, `html/index.html`

### 1.4.3

- Fixed names, jobs and restricted frequencies on Qbox
- `config.lua` stays editable in escrowed copies

### 1.4.2

- Civilians are now blocked by default on Nat2K15 servers once a restricted range is set
- Updated the README

## zkd_gsr

### 1.4.1

- The server console shows its version on start, and tells you when there is an update

### 1.4.0

- New config screen: `/zkd_gsr:config` changes every setting and all text in game, with a preview of the test card. It needs the `zkd_gsr.admin` permission
- Add a sink inside an MLO by standing at it and choosing **Add my position**
- Settings are live as soon as you save, without a restart
- The page is now one file, `web/index.html`. The logo moved to `web/images/`

### 1.3.0

- Added the `CanSwab` and `Swab` client exports, used by `zkd_interact`

### 1.2.0

- Uses the law enforcement setting from Nat2K15's framework
- Access updates as soon as a player changes character

### 1.1.0

- New look to match zkd_radio

## zkd_notify

### 0.3.1

- The server console shows its version on start, and tells you when there is an update

### 0.3.0

- Rebuilt from the ground up, with the same look. Every export, event and setting still works
- New config screen: `/zkd_notify:config`, with a live preview. It needs the `zkd_notify.admin` permission
- New setting: `Config.PlayersCanChange` chooses what players can change for themselves
- New server exports: `Notify` and `Remove`
- Progress bars now show the key the player has bound to cancel them
- The page is now one file, `html/index.html`. The logo moved to `html/images/`

### 0.2.7

- Fixed the top-center and bottom-center positions showing on the left

### 0.2.6

- Corrected the shim path in the install guide
- `exports/shim.lua` stays readable in escrowed copies
