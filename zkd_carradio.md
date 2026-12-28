# zkd_carradio

**A configurable in-vehicle tablet for FiveM, developed by Zarkoma.**

zkd_carradio brings a CarPlay-inspired interface to supported vehicles. Players can play supported audio links in positional 3D audio, control vehicle functions, view track information and enjoy a customisable tablet interface.

The resource uses **xsound** for positional audio. It does not require or modify pma-voice.

## Features

- CarPlay-inspired tablet interface with draggable positioning.
- Six colour themes: red, blue, green, purple, orange and gold.
- Server-configured default theme.
- YouTube and direct audio URL playback.
- Positional 3D audio that follows the vehicle.
- Configurable audio distance and streaming range.
- Audio range increases when windows, doors or convertible roofs are open.
- Late-arriving players synchronise with the current track position.
- Playback controls: play, pause, resume, stop, seek and volume.
- Recent track history stored locally.
- Vehicle controls for engine, lights, hazards, interior light, windows, doors, bonnet, boot and convertible roof.
- Welcome screen, vehicle information and optional Discord track logging.
- Configurable access control.
- QB-Core, Qbox, ESX, Nat2k15 and standalone support.

## Requirements

- FiveM server.
- [xsound](https://github.com/Xogy/xsound).
- One of the supported frameworks if using framework-based access control.

## Installation

1. Download and extract the resource.
2. Place the `zkd_carradio` folder in your server resources.
3. Install xsound and ensure its folder is named `xsound`.
4. Configure `config.lua`.
5. Add the resources to `server.cfg` in this order:

```cfg
ensure xsound
ensure framework
ensure zkd_carradio
```

Replace `framework` with your framework resource name. Omit that line for standalone servers.

## Framework configuration

Set the framework in `config.lua`:

```lua
Config.Framework = "auto"
```

Supported values:

| Value | Framework |
|---|---|
| `auto` | Automatic detection |
| `qb-core` | QB-Core |
| `qbox` | Qbox |
| `esx` | ESX |
| `nat2k15` | Nat2k15 |
| `standalone` | No framework |

Automatic detection checks Nat2k15, Qbox, QB-Core and ESX, then falls back to standalone.

## Access control

Choose how players can access the tablet:

```lua
Config.AccessMode = "open"
```

| Mode | Behaviour |
|---|---|
| `open` | Anyone in an eligible vehicle can use the tablet. |
| `job` | Only jobs listed in `Config.AllowedJobs` can use it. |
| `ace` | Requires the configured ACE permission. |
| `nat2k15` | Uses the Nat2k15 civilian-level check. |

### Job access

```lua
Config.AccessMode = "job"
Config.AllowedJobs = {
    "police",
    "ambulance",
    "mechanic"
}
```

Job names must match the names configured on your server.

### ACE access

```lua
Config.AccessMode = "ace"
Config.AcePermission = "zkd_carradio.use"
```

Example server.cfg permission:

```cfg
add_ace group.admin zkd_carradio.use allow
```

### Nat2k15 access

```lua
Config.Framework = "nat2k15"
Config.AccessMode = "nat2k15"
Config.CivilianLevels = { "civ_level" }
```

The Nat2k15 mode uses the configured civilian level list.

## Themes

Set the default tablet accent theme:

```lua
Config.Theme = "red"
```

Available themes: `red`, `blue`, `green`, `purple`, `orange`, `gold`.

The configured theme is applied whenever the tablet opens. The resource does not currently expose a player-side theme selector; the server owner controls the theme through the config.

Set the displayed brand:

```lua
Config.BrandName = "Car Radio"
```

## General configuration

```lua
Config.Command = "carplay"
Config.DefaultKey = ""

Config.VehicleClasses = {
    0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 11, 12, 20
}
```

`DefaultKey` can be left blank so players can bind the command through FiveM key bindings. `VehicleClasses` controls which vehicle classes can open the tablet.

## Music configuration

```lua
Config.Music = {
    DefaultVolume = 50,
    MaxVolume = 100,
    HearOpen = 16.0,
    HearClosed = 10.0,
    StreamRange = 120.0,

    YouTubeHosts = {
        "youtube.com",
        "www.youtube.com",
        "m.youtube.com",
        "music.youtube.com",
        "youtu.be"
    },

    AudioExtensions = {
        "mp3", "ogg", "wav", "m4a", "aac", "opus"
    },
}
```

- `DefaultVolume`: initial playback volume (0–100).
- `MaxVolume`: maximum permitted playback volume.
- `HearOpen`: distance at which audio can be heard when the vehicle is open.
- `HearClosed`: distance when the vehicle is closed.
- `StreamRange`: maximum distance at which clients load a vehicle's audio stream.
- `YouTubeHosts`: accepted YouTube domains.
- `AudioExtensions`: accepted direct audio file extensions.

Only use links that your server is authorised to play. Availability of YouTube playback depends on the audio playback environment and the supplied link.

## Track warning and logging

The warning is displayed before playback:

```lua
Config.Warning = "Only play audio permitted by your server rules."
```

Optional Discord webhook logging:

```lua
Config.Webhook = ""
```

Set this to a Discord webhook URL to log track playback. Keep webhook URLs private and do not share them in public configuration screenshots.

## Controls

| Control | Action |
|---|---|
| `/carplay` | Open or close the tablet |
| Configured key | Open or close the tablet |
| Drag top bar | Move the tablet |
| Double-click top bar | Reset tablet position |
| Tablet buttons | Navigate apps and control vehicle/music functions |
| Escape | Close the tablet |

The tablet can only be opened while inside an eligible vehicle. Vehicle control actions are restricted to the driver where appropriate.

## Support

**Developed by Zarkoma**

Discord: **@zarkomaofficial**  
Support server: https://discord.gg/jRND4xZ8DN

When reporting an issue, include your framework, framework version, xsound version, zkd_carradio version and relevant client/server console errors.

---

**zkd_carradio — Developed by Zarkoma.**

## New in 1.1

Settings screen (4 styles, 9 accents plus custom colour, screen size, clock format, welcome toggle), favourites, 15-second skip and mute. Server defaults: `Config.Theme`, `Config.Skin`, `Config.BrandName`.

Neon lights (Car screen, driver only, vehicles with a neon kit): preset or custom colour, rainbow, and a beat pulse at a tapped tempo.
