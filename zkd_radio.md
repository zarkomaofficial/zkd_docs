# zkd_radio

**A modern, feature-rich handheld radio system for FiveM.**

Developed by **Zarkoma**, zkd_radio is a feature-rich handheld radio resource built on top of **pma-voice**, providing an immersive communication experience with department-restricted frequencies, talkover protection, nearby radio monitoring, custom audio, player identification, customisable colour themes and multi-framework compatibility.

zkd_radio does not modify pma-voice. All radio voice transmission continues to be handled by pma-voice.

---

## Features

### Radio Interface
- Modern handheld radio interface.
- Red-and-black default visual theme.
- Rounded interface elements.
- Multiple selectable colour themes.
- Customisable radio opening key.
- Adjustable radio volume and channel controls.
- Direct frequency entry.
- Up to 8 saved favourite frequencies.
- Radio power controls.
- Configurable radio activity list.

### Colour Themes

zkd_radio includes multiple colour themes, allowing servers and individual players to customise the appearance of the radio.

Available themes:

| Theme | Description |
|---|---|
| Red | Original red-and-black theme |
| Blue | Blue accents |
| Green | Green accents |
| Purple | Purple accents |
| Orange | Orange accents |
| Gold | Gold accents |

**Server default theme**

Server owners can configure the default theme through `config.lua`:

```lua
Config.Theme = "red"
```

**Player preferences**

Players can override the server's default theme through:

`Radio → Settings → Colour Theme`

- Theme changes apply immediately.
- Individual preferences are saved.
- The server default is used when a player has no saved preference.

### Player Identification
- Customisable player names and callsigns.
- Separate name and callsign configuration.
- Character-based profile storage.
- Automatic character name detection.
- Callsigns and names displayed in the radio activity list.

### Frequency Management
- Configurable frequency ranges.
- Department-restricted frequencies.
- Configurable restricted job permissions.
- Standalone ACE permission support.
- Framework-aware character and permission checks.
- Automatic disconnection when a character loses access to a restricted frequency.

### Talkover Protection
- Prevents multiple players from transmitting simultaneously on protected frequencies.
- Busy-tone feedback when another player is transmitting.
- Automatically blocks conflicting transmissions.
- Integrated with pma-voice channel checks.

### Nearby Radio Monitoring
- Hear nearby players' radio transmissions through their active radios.
- Configurable proximity detection.
- Reduced-volume nearby radio playback.
- Radio audio effects.
- Duplicate transmissions merged when multiple nearby radios monitor the same channel.
- Prevents duplicated radio audio when already within the configured distance of the transmitting player.

### Audio System

Includes five customisable radio sound effects:

| Sound | Description |
|---|---|
| `self_permit.wav` | Played when you begin transmitting. |
| `self_squelch.wav` | Played when you stop transmitting. |
| `self_deny.wav` | Played when transmission is denied. |
| `unit_permit.wav` | Played when another player begins transmitting. |
| `unit_squelch.wav` | Played when another player stops transmitting. |

Additional functionality:
- Independent radio and beep volume controls.
- Per-player beep volume settings.
- Reduced-volume audio for nearby radios.
- Suppression of pma-voice microphone clicks to prevent overlapping sounds.

### Radio Activity List

zkd_radio supports two different radio activity list display styles.

**1. UI Radio List**

- Modern NUI-based radio activity list.
- Displays players connected to the current frequency.
- Displays callsigns and player names.
- Automatically sorts entries by callsign.
- Movable interface positioning.
- Drag-and-drop positioning with a Done button.

**2. 2D Text Radio List**

- Native GTA/FiveM 2D text rendered directly onto the screen.
- Lightweight alternative to the NUI radio list.
- Displays radio participants and their identification.
- Similar presentation style to scully_radio2.

**Display mode is controlled exclusively through `config.lua`.** Players cannot change the radio list display type through the radio settings menu.

Configure the preferred display:

```lua
Config.RadioListDisplay = "ui"
```

Available options:

| Value | Display |
|---|---|
| `ui` | NUI radio activity list |
| `2d` | Native 2D text display |

**2D positioning configuration**

When using the 2D display, its positioning and dimensions can be configured:

```lua
Config.RadioList2D = {
    x = 0.775,
    y = 0.20,
    width = 0.205,
    lineHeight = 0.023,
}
```

**Radio list modes**

Both display types support three configurable modes:

- **On:** Displays everyone connected to the current frequency.
- **Talking:** Displays only players currently transmitting.
- **Off:** Hides the activity list.

---

## Framework Compatibility

zkd_radio supports multiple FiveM frameworks while retaining its original Nat2k15 compatibility.

| Framework | Compatibility |
|---|---|
| Nat2k15 | Supported |
| QB-Core | Supported |
| Qbox | Supported |
| ESX | Supported |
| Standalone | Supported |

### Framework Configuration

Configure your preferred framework through `config.lua`:

```lua
Config.Framework = 'auto'
```

Available options:

| Value | Framework |
|---|---|
| `auto` | Automatic detection |
| `nat2k15` | Nat2k15 |
| `qb-core` | QB-Core |
| `qbox` | Qbox |
| `esx` | ESX |
| `standalone` | Standalone |

Automatic detection checks frameworks in this order:

1. Nat2k15
2. Qbox
3. QB-Core
4. ESX
5. Standalone

**Nat2k15 compatibility:** The original `getServerFunctions()` player lookup and `NAT2K15:CHECKSQL` character-switch integration are retained.

### Restricted Frequency Permissions

QB-Core, Qbox and ESX servers can configure authorised jobs through `Config.RestrictedJobs`.

Standalone servers can use ACE permissions:

```cfg
add_ace group.leo zkd_radio.restricted allow
```

---

## Requirements

- FiveM server.
- pma-voice.
- One of the supported frameworks, or standalone mode.

### pma-voice Installation & Configuration

zkd_radio uses pma-voice as its underlying voice communication system. pma-voice must be installed and running before zkd_radio.

**1. Install pma-voice**

Download pma-voice from its official repository:

https://github.com/AvarianKnight/pma-voice

Extract the resource into your server's resources directory.

**2. Configure server.cfg**

Ensure pma-voice starts before zkd_radio:

```cfg
ensure pma-voice
```

**3. Configure the radio key**

pma-voice's default radio transmission key is Left Alt.

Players can change this through:

`Settings → Key Bindings → FiveM → Talk over Radio`

This is recommended for servers where Left Alt is already used for third-eye interactions.

**4. Configure pma-voice settings**

Ensure radio functionality is enabled in your pma-voice configuration. Do not disable radio channels or replace pma-voice's radio transmission functionality.

zkd_radio handles the radio interface and additional radio features, while pma-voice remains responsible for voice transmission.

**5. Start zkd_radio**

Add the following to your `server.cfg`:

```cfg
ensure pma-voice
ensure framework
ensure zkd_radio
```

Replace `framework` with your actual framework resource name. For standalone installations, omit that line.

Do not modify pma-voice's source files for zkd_radio compatibility.

---

## Installation

1. Download and extract zkd_radio.
2. Place the `zkd_radio` folder inside your server's resources directory.
3. Install and configure pma-voice.
4. Open `config.lua`.
5. Select your preferred framework.
6. Choose your server's default colour theme.
7. Select your preferred radio list display (`ui` or `2d`).
8. Configure restricted frequencies and authorised jobs as required.
9. Add the resource start commands to your `server.cfg`.
10. Restart your server.

---

## Controls

| Control | Action |
|---|---|
| F10 | Open or close radio |
| `/radio` | Open or close radio |
| Volume knob click | Power radio on/off |
| Volume knob scroll | Adjust radio volume |
| Channel knob scroll | Change frequency |
| Home | Enter a frequency |
| Connect | Join selected frequency |
| Disconnect | Leave current frequency |
| ★ Favourites | Access saved frequencies |
| ⚙ Settings | Open radio settings |
| Arrow keys | Adjust frequency |
| Escape | Close radio |

The F10 key can be rebound through **Settings → Key Bindings → FiveM**.

### Radio Activity List Commands

| Command | Action |
|---|---|
| `/radiolist` | Cycle display modes |
| `/radiolist on` | Display everyone connected |
| `/radiolist talking` | Display transmitting players only |
| `/radiolist off` | Hide the activity list |
| `/radiolist move` | Reposition the UI activity list |

---

## Configuration

zkd_radio includes configurable options for:

- Framework selection and automatic detection.
- Default colour theme.
- Radio list display type.
- 2D radio list positioning and dimensions.
- Frequency ranges.
- Restricted frequency ranges.
- Restricted access levels and jobs.
- Talkover protection.
- Nearby radio detection distance.
- Nearby radio playback volume.
- In-person voice distance.
- Radio transmission behaviour.
- Starting beep volume.
- Radio opening key and command.
- Radio prop.
- Player name and callsign length limits.

All primary server settings can be managed through `config.lua`.

---

## Sounds

Radio sound files are located in:

`html/sounds/`

| File | Usage |
|---|---|
| `self_permit.wav` | Your transmission starts. |
| `self_squelch.wav` | Your transmission ends. |
| `self_deny.wav` | Your transmission is denied. |
| `unit_permit.wav` | Another player's transmission starts. |
| `unit_squelch.wav` | Another player's transmission ends. |

Beeps have their own independent volume setting, separate from the radio volume.

---

## Important Information

- zkd_radio uses pma-voice for all radio voice transmission.
- No modifications to pma-voice are required.
- Players using pma-voice's default radio key (Left Alt) may wish to rebind it to avoid conflicts with third-eye interactions.
- Talkover protection prevents simultaneous transmissions, although a fraction of a second of overlapping audio may occur if two players transmit at precisely the same moment.
- Ensure pma-voice and your selected framework are started before zkd_radio.
- The server controls the available radio list display type.
- Players can customise their colour theme independently of the server default.

---

## Developer & Support

**Developed by Zarkoma**

For installation assistance, bug reports, compatibility questions or general support, contact the developer through Discord.

**Discord:** `@zarkomaofficial`

**Support Server:** https://discord.gg/jRND4xZ8DN

When requesting support, please include:

- Your FiveM framework.
- Your pma-voice version.
- Your zkd_radio version.
- Your configured colour theme.
- Your radio list display type.
- Relevant client and server console errors.

---

**zkd_radio**

*Developed by Zarkoma.*
