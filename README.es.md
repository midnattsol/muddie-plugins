# Plugins de Muddie

Plugins para Muddie, un cliente de
MUD. Cada carpeta de aquí es un plugin para un MUD: sus scripts, sus reglas
y una plantilla de perfil que lo usa.

Muddie descarga los plugins por sí mismo. Lee `plugins.zip` de la última
versión publicada de este repositorio, así que no hay nada que instalar a
mano. English: [README.md](README.md).

## Reinos de Leyenda

Sus indicadores, canales en pestañas y mapa, por GMCP. Si tu personaje aún no
lo tiene activado, escribe una vez en el juego `consentir gmcp on`: se queda
guardado, y el plugin te avisa si no llega nada. Además, para jugar de oído, cada parte en su script, que
se puede apagar sola en el editor:

- **Modos de juego** (`modes.luau`): original, combate, experiencia e
  inactivo, cada uno lee más o menos del juego. Se cambian con `modo` (el
  siguiente), `modo xp`, `modo?`, o en la pestaña del plugin o la paleta.
  `silencio` deja de leer el juego y lo vuelve a leer.
- **Listas** (`history.luau`): lo dicho en la sala (`hsala`), las telepatías
  (`htels`) y lo que pasa en combate (`heventos`), para recorrerlas y copiar
  una. `r texto` responde por telepatía al último que te escribió; `rt` elige
  a quién.
- **Vida** (`life.luau`): cuánta pierdes o ganas, avisos por debajo de la
  mitad, del 30 % y del 10 %, y los últimos cambios (`hvida`). Un golpe de más
  de 200 saca del modo experiencia.
- **Quién llega y se va** (`movement.luau`), dicho corto y guardado (`hmov`),
  y un objetivo: el primero de tu `nick x`, u `obj nombre`; se avisa cuando
  está en la sala.
- **Corrector** (`lib/corrector.luau`, un módulo que usan las listas): lo que
  escriben otros jugadores se lee sin signos que molestan ni la raza tras el
  nombre, sin cambiar lo que se ve.
- **Teclas como en VipMud** (`keys.luau`), apagadas hasta que las enciendas
  con `teclasrl`, o en la pestaña del plugin o la paleta: Alt con u, i, o, j, k, l, 7, 8, 9,
  m, coma y punto para caminar (también por el mapa), Alt+1 y Alt+2 la vida y
  la energía, F2 a F5 lo último de cada lista y con Mayúsculas la lista, F11
  el modo y F12 el silencio.

### Sonidos

`sounds.luau` pone los sonidos de [ScriptsRL](https://github.com/DPrenC/ScriptsRL),
de Rhomdur y Enorthus, con su permiso: la vida que baja, una y otra vez hasta
que sube; que te atacan, una muerte, alguien descubierto; una telepatía, lo
que se dice en la sala; quién llega y se va, por el lado por el que viene; el
objetivo; los modos y el silencio. No son parte del plugin: Muddie descarga
del repositorio de ScriptsRL solo los que se usan aquí, una vez, y los guarda.

Están activados con lector de pantalla y desactivados sin él. `sonidos` los
cambia, como la pestaña del plugin y la paleta. Cada grupo tiene su volumen,
de 0 a 100, en la pestaña del plugin o con `volumen alertas 40`, y `alertas`, `combate`, `mensajes`, `movimiento` o
`ambiente`; sin cifra, se dice cuál tiene. Quien ya tenga ScriptsRL puede
poner el contenido de su carpeta `sounds/RL` en la carpeta `sounds` del
perfil: se usan esos, y no se descarga nada.

### Cómo está hecho

Cada script hace una cosa, y dice al principio qué y cómo:

| Script | Qué hace |
|---|---|
| `reinos.luau` | Lo que se pide al MUD por GMCP, y una lista del resto |
| `states.luau` | Los estados del personaje, en el indicador Efectos |
| `channels.luau` | Cada canal en su pestaña |
| `rooms.luau` | El mapa, y seguirte por él |
| `prompting.luau` | Tus prompts: aprendidos, sin leerse, y lo que llega detrás de uno en su línea, tomado como una línea propia |
| `aloud.luau` | Lo que cambia de los estados, dicho |
| `modes.luau`, `history.luau`, `movement.luau`, `life.luau`, `keys.luau`, `sounds.luau` | Como arriba |

Lo que eliges de él, el modo, los sonidos y sus volúmenes, las teclas y si el
mapa aprende, está en su pestaña de **Plugins** del perfil, y tu IA también
puede cambiarlo.

Y cuatro módulos, en `lib`, que no hacen nada por sí solos y que comparten los
scripts:
`phrases.luau`, todo lo que escribe el juego que el plugin reconoce por sus
palabras, en un solo sitio, para que si Reinos cambia cómo dice algo se cambie
ahí y en ningún otro; `prompt.luau`, qué es un prompt; `common.luau`, el modo y
las listas; y `corrector.luau`.

## Contribuir

Cómo hacer un plugin, paso a paso, y cómo ayudarse de una IA:
[plugins.es.md](https://github.com/midnattsol/muddie/blob/main/docs/plugins.es.md),
con cada función en
[scripting.es.md](https://github.com/midnattsol/muddie/blob/main/docs/scripting.es.md).


Un plugin es una carpeta en el nivel superior con:

- `plugin.toml`: el nombre, una descripción corta (`about`), los MUD para
  los que es (`hosts` y `names`), `api`, la API de scripts para la que está
  hecho, `muddie`, la versión más antigua de Muddie que puede instalarlo,
  como `X.Y.Z`, y `version`, la suya, que pone cada release (añade su
  plugin.toml a `extra-files` en `release-please-config.json`). `depends`
  puede nombrar los plugins que necesita.
- `rules.toml` y `template.toml`: las reglas que configura y la plantilla
  de perfil para el MUD.
- uno o más scripts `*.luau`, y sus módulos, si tiene, en `lib`.

Nada más, y sin otras carpetas dentro de la carpeta del plugin. Antes de abrir una
pull request, ejecuta:

```sh
python3 tools/check.py   # revisa cada carpeta de plugin
python3 tools/api.py     # revisa el uso de la API de Muddie, con luau-analyze
python3 tools/pack.py    # crea plugins.zip en la raíz del repositorio
```

Necesitan Python 3.11 o posterior, y api.py también luau-analyze. Los mensajes de commit siguen
[Conventional Commits](https://www.conventionalcommits.org/).

## Publicar versiones

Las versiones las gestiona [release-please](https://github.com/googleapis/release-please-action).
Un commit en `main` actualiza una pull request de versión. Al fusionar esa
pull request se crea la versión y su etiqueta, y el CI sube `plugins.zip` a
ella.

## Licencia

Se distribuye bajo cualquiera de estas dos licencias, a tu elección:

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- Licencia MIT ([LICENSE-MIT](LICENSE-MIT))
