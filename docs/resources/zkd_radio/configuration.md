# Configuration

Change these in game with `/zkd_radio:config`, or in `config.lua`. See [In-game settings](../../getting-started/in-game-settings.md) for how the two work together.

## Look

| Setting | Default | What it does |
|---|---|---|
| `Config.Theme` | `"red"` | `red`, `blue`, `green`, `purple`, `orange` or `gold` |
| `Config.RadioListDisplay` | `"ui"` | `ui` for a panel, `2d` for plain text |
| `Config.RadioList2D` | | Title, position and size of the plain text list |
| `Config.Prop` | `"prop_cs_hand_radio"` | The radio in the player's hand while it's open |

Players can pick their own theme. The list type is set by the server only.

<figure><img src="../../.gitbook/assets/zkd_radio_2d_list.png" alt="The plain text radio list" width="300"></figure>

## Frequencies

| Setting | Default | What it does |
|---|---|---|
| `Config.MinFrequency` | `1.0` | Lowest frequency |
| `Config.MaxFrequency` | `999.9` | Highest frequency |
| `Config.Restricted` | `{}` (off) | See [Restricted frequencies](restricted-frequencies.md) |
| `Config.Talkover` | `1.0` to `10.9` | Only one person can talk at a time here |

## Nearby audio

| Setting | Default | What it does |
|---|---|---|
| `Config.Nearby.enabled` | `true` | People nearby can hear your radio |
| `Config.Nearby.range` | `15.0` | How far it carries, in metres |
| `Config.Nearby.volume` | `0.5` | How loud it is, from 0 to 1 |
| `Config.Nearby.inPerson` | `4.0` | This close to the talker, you hear them in person instead |
| `Config.InPerson.enabled` | `true` | People near you hear your real voice while you transmit |

## Opening and names

| Setting | Default | What it does |
|---|---|---|
| `Config.OpenKey` | `"F10"` | Default key |
| `Config.OpenCommand` | `"radio"` | Command that opens the radio |
| `Config.ListCommand` | `"radiolist"` | Command for the radio list |
| `Config.Beeps.default` | `20` | Beep volume for new players, in % |
| `Config.Beeps.step` | `5` | How much each press of + or - changes it, in % |
| `Config.MaxName` | `32` | Longest name |
| `Config.MaxCallsign` | `12` | Longest callsign |

## Sounds

Replace these in `html/sounds/`, keeping the same names:

| File | Plays when |
|---|---|
| `self_permit.wav` | You start talking |
| `self_squelch.wav` | You stop talking |
| `self_deny.wav` | You're blocked from talking |
| `unit_permit.wav` | Someone else starts talking |
| `unit_squelch.wav` | Someone else stops talking |
