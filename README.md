# Muddie plugins

Plugins for Muddie, a MUD client.
Each folder here is one plugin for one MUD: its scripts, its rules, and a
profile template that uses it.

Muddie downloads the plugins by itself. It reads `plugins.zip` from the
latest release of this repository, so there is nothing to install by hand.
Español: [README.es.md](README.es.md).

## Reinos de Leyenda

Its gauges, channels in tabs and map, over GMCP. If your character does not
have it on yet, type `consentir gmcp on` in the game once: it is kept, and the
plugin tells you if nothing comes. Besides, to play by ear, each part in its own script, which can
be switched off alone in the editor:

- **Ways of playing** (`modes.luau`): original, combat, experience and idle,
  each reading more or less of the game. Changed with `modo` (the next),
  `modo xp`, `modo?`, or in the plugin's tab or the palette. `silencio`
  stops reading the game and reads it again.
- **Lists** (`history.luau`): what was said in the room (`hsala`), the tells
  (`htels`) and what happens in a fight (`heventos`), to go through and copy
  one. `r text` replies by telepathy to the last who told you; `rt` chooses
  whom.
- **Life** (`life.luau`): how much you lose or gain, warnings under half,
  30 % and 10 %, and the last changes (`hvida`). A hit of more than 200
  leaves the experience mode.
- **Who comes and goes** (`movement.luau`), said short and kept (`hmov`), and
  a target: the first of your `nick x`, or `obj name`; told when it is in the
  room.
- **Corrector** (`lib/corrector.luau`, a module the lists use): what other
  players write is read without annoying signs nor the race after the name,
  without changing what is shown.
- **Keys as in VipMud** (`keys.luau`), off until you switch them on with
  `teclasrl`, or in the plugin's tab or the palette: Alt with u, i, o, j, k, l, 7, 8, 9, m,
  comma and period to walk (on the map too), Alt+1 and Alt+2 life and energy,
  F2 to F5 the last of each list and with Shift the list, F11 the mode and F12
  quiet.

### Sounds

`sounds.luau` plays the sounds of [ScriptsRL](https://github.com/DPrenC/ScriptsRL),
by Rhomdur and Enorthus, with their permission: life running low, again and
again until it rises; being attacked, a kill, someone found hiding; a tell,
what is said in the room; who comes and goes, to the side they come by; the
target; the modes and quiet. They are not part of the plugin: Muddie fetches
from ScriptsRL's repository only those played here, once, and keeps them.

They are on with a screen reader, and off without. `sonidos` switches them,
as the plugin's tab and the palette do. Each group has its volume, from 0 to
100, in the plugin's tab or with `volumen alertas 40`, and `alertas`, `combate`, `mensajes`, `movimiento`
or `ambiente`; with no figure, it is said. Who already has ScriptsRL can put
the contents of its `sounds/RL` folder in the profile's `sounds` folder:
those are played, and nothing is fetched.

### How it is made

Each script does one thing, and says at its top what and how:

| Script | What it does |
|---|---|
| `reinos.luau` | What the MUD is asked to send over GMCP, and a list of the rest |
| `states.luau` | The character's states, in the gauge Efectos |
| `channels.luau` | Each channel in its tab |
| `rooms.luau` | The map, and the player followed on it |
| `prompting.luau` | Your prompts: learned, not read, and what comes after one on its line taken as a line of its own |
| `aloud.luau` | What changes of the states, said |
| `modes.luau`, `history.luau`, `movement.luau`, `life.luau`, `keys.luau`, `sounds.luau` | As above |

What you choose of it, the mode, the sounds and their volumes, the keys and
whether the map learns, is in its tab of the profile's **Plugins**, and your
AI can change it too.

And four modules, in `lib`, which make nothing by themselves and the scripts
share: `phrases.luau`, everything the game writes that the plugin knows by its words,
in one place, so that if Reinos changes how it says something it is changed
there alone; `prompt.luau`, what a prompt is; `common.luau`, the mode and
lists; and `corrector.luau`.

## Contributing

How to make a plugin, step by step, and how to have an AI help:
[plugins.md](https://github.com/midnattsol/muddie/blob/main/docs/plugins.md),
with every function in
[scripting.md](https://github.com/midnattsol/muddie/blob/main/docs/scripting.md).


A plugin is a folder at the top level with:

- `plugin.toml`: the name, a short description (`about`), the MUDs it is for
  (`hosts` and `names`), `api`, the API of scripts it is made for,
  `muddie`, the oldest Muddie version that can install it, as `X.Y.Z`, and
  `version`, its own, which each release puts there (add its plugin.toml to
  `extra-files` in `release-please-config.json`). `depends` may name the
  plugins it needs.
- `rules.toml` and `template.toml`: the rules it sets up and the profile
  template for the MUD.
- one or more `*.luau` scripts, and its modules, if any, in `lib`.

Nothing else, and no other folder inside the plugin folder. Before you open a
pull request, run:

```sh
python3 tools/check.py   # checks every plugin folder
python3 tools/api.py     # checks the use of the API of Muddie, with luau-analyze
python3 tools/pack.py    # builds plugins.zip in the repository root
```

They need Python 3.11 or later, and api.py luau-analyze too. Commit messages follow
[Conventional Commits](https://www.conventionalcommits.org/).

## Releases

Releases are made by [release-please](https://github.com/googleapis/release-please-action).
Merging a commit to `main` updates a release pull request. Merging that pull
request creates the release and its tag, and CI uploads `plugins.zip` to it.

## Licence

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT license ([LICENSE-MIT](LICENSE-MIT))

at your option.
