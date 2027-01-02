# Configuration

Change these in game with `/zkd_megaphone:config`, or in `config.lua`. See [In-game settings](../../getting-started/in-game-settings.md) for how the two work together.

## Handheld megaphone

These are inside `Config.Hand`.

| Setting | Default | What it does |
|---|---|---|
| `enabled` | `true` | Players can use it |
| `ranges` | 50, 25 and 90 m | The ranges players pick from. The first one is used until they do |
| `raise` | `'talking'` | `'talking'` holds it up while you speak, `'always'` all the time |
| `inVehicles` | `false` | Keeps it out inside vehicles |
| `blockWeapons` | `true` | No weapons while it's out |
| `blockSprint` | `false` | No running while it's out |
| `key` | `''` | Default key. Needs a restart |

## Car PA

These are inside `Config.PA`.

| Setting | Default | What it does |
|---|---|---|
| `enabled` | `true` | Players can use it |
| `ranges` | 80, 40 and 150 m | The ranges players pick from |
| `mode` | `'hold'` | `'hold'` to talk, or `'toggle'` to press for on and off |
| `pushToTalk` | `true` | With `'hold'`, the key opens the microphone too |
| `emergency` | `true` | Every vehicle in GTA's emergency class has a PA |
| `anyVehicle` | `false` | Every vehicle has a PA |
| `vehicles` | none | Other vehicles, each with its own range if you want |
| `seats` | `'front'` | `'driver'`, `'front'` or `'all'` |
| `engine` | `false` | The engine has to be running |
| `key` | `''` | Default key. Needs a restart |

Ranges can be up to **300 m**. Beyond that, the game doesn't know who is there.

## Types and styles

`Config.Look` sets the type and style players start with, and which ones they can pick.

- **Types:** Classic, Compact, Heavy duty, Tactical and Vintage.
- **Styles:** 16 colours, from Blackout and Police blue to Hi-vis yellow and Pink.

To give everyone the same one, take `'type'` and `'style'` out of `Config.PlayersCanChange`.

You can add your own model to `Config.Types`. Its grip has to be at 0, 0, 0, and its horn has to point along X.

## Voice effect

| Setting | Default | What it does |
|---|---|---|
| `Config.Effect.hand` | `'classic'` | Effect for the megaphone |
| `Config.Effect.pa` | `'bullhorn'` | Effect for the car PA |
| `Config.Effect.volume` | `1.0` | Volume, from `0.0` to `1.0` |

Choose `'classic'`, `'clean'`, `'harsh'`, `'bullhorn'`, `'custom'` or `'none'`. With `'custom'`, you set the tone, buzz and distortion yourself in `Config.Effect.custom`.

## On screen and clicks

`Config.Hud` sets the label that shows while it's on, and `Config.Click` sets the click that everyone close by hears. All text is in `Config.Text`.

## If it sits wrong in the hand

Type `/megaphone adjust`. It needs the `zkd_megaphone.admin` permission.

| Key | What it does |
|---|---|
| Arrow keys, Page Up, Page Down | Move it |
| G | Switch between moving and rotating |
| H | Switch between held up and held down |
| Left Alt | Slower |
| Enter | Save for everyone |
| Backspace | Cancel |

## If a range is too short or too long

Change `Config.NativeAudioScale` in `config.lua`. Lower it if the megaphone doesn't reach as far as it says.
