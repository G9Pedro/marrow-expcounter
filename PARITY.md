# Parity with EXP Counter

Upstream: [Mars-The-Planet/EXP-Counter](https://github.com/Mars-The-Planet/EXP-Counter), commit
`b13300e7a10f512af15e0d362f38c6fc90032062`, MIT. The published jar is newer than that source and was
followed: `expcounter-26.4.1-fabric-2.7.jar`, sha512 `c43a2d20f132a236...`.

## Features

| Upstream | Here |
|---|---|
| `points/needed` above the bar | Same |
| Total experience | Same |
| `show_next_level`, `show_total` | Same |
| `color_next_level`, `color_total` | Same |
| Four position options | Same, kept between -10000 and 10000 |
| Settings screen (Deimos) | Marrow's settings screen |
| English, Spanish and Chinese option names | Same |

## Differences

| Upstream | Here | Why |
|---|---|---|
| `render_on_top_of_locator_bar` | Missing, the counters act as with `true` (the default) | No operation says whether the locator bar is shown |
| Also shown in Creative while the locator bar is up | Not shown | Same reason |
| Hidden while the jump bar is drawn | Hidden on every mount that can have one | Same reason |

## Better than the original

| Upstream | Here | Proof |
|---|---|---|
| `(int) (needed * progress)` can show one point too few | Rounded | Test "a whole point is not lost to rounding" |
| Builds both texts and measures them every frame | Only when the experience changes | Test "a frame with the same experience allocates nothing" |

## Cost

Per frame: one read of the player, one of the experience and two text draws.
