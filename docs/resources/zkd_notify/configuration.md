# Configuration

Change these in game with `/zkd_notify:config`, or in `config.lua`. They are your server's defaults. Players can change most of them with `/notify settings`, and their choice wins.

See [In-game settings](../../getting-started/in-game-settings.md) for how the two work together.

| Setting | Default | Options |
|---|---|---|
| `Config.Position` | `"top-right"` | `top-left`, `top-center`, `top-right`, `center-left`, `center-right`, `bottom-left`, `bottom-center`, `bottom-right` |
| `Config.Theme` | `"tinted"` | `tinted`, `dark`, `light`, `glass` |
| `Config.Color` | `"red"` | `red`, `orange`, `yellow`, `limegreen`, `darkgreen`, `lightblue`, `cyan`, `darkblue`, `purple`, `pink`, `blurple` |
| `Config.Style` | `"border"` | `border`, `bar`, `top`, `solid` |
| `Config.ToneColors` | `true` | Success, error and alert use green, red and amber |
| `Config.Scale` | `100` | `80` to `130` |
| `Config.Duration` | `6000` | Time on screen, in ms |
| `Config.Sound` | `true` | |
| `Config.SoundVolume` | `0.5` | `0.0` to `1.0` |
| `Config.MaxStack` | `5` | Most notifications in one position |
| `Config.ProgressPosition` | `"bottom-center"` | `bottom-center`, `center`, `top-center` |
| `Config.Command` | `"notify"` | |
| `Config.CancelKey` | `"X"` | Cancels a progress bar |
| `Config.PlayersCanChange` | Everything | `position`, `color`, `style`, `theme`, `tonecolors`, `scale`, `duration`, `sound`, `progress`. Everyone uses your setting for the ones you remove |
| `Config.Admin` | `"zkd_notify.admin"` | Permission for the config screen |
| `Config.HideGameFeed` | `false` | See [Replacing GTA notifications](gta-notifications.md) |

## Sounds

Replace these in `html/sounds/`, keeping the same names:

- `notification.ogg` for most notifications
- `error.ogg` for errors

## Flaticon icons

With `Config.Flaticon.enabled = true`, notifications can use Flaticon icons. They load from the internet on each player's PC. Flaticon's free licence asks for credit, so check their terms.
