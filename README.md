# EXP Counter (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![EXP Counter in the game](./docs/cover.webp)

![level16](./docs/level16.webp)

![level17](./docs/level17.webp)
<!-- /pictures -->

Shows how many experience points you have towards the next level (`24/47`) and in total, above the
experience bar. For Minecraft `26.4.1` with [Marrow](https://marrowmc.com), written in Blood. Client
side: it works on any server.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [Mars-The-Planet/EXP-Counter](https://github.com/Mars-The-Planet/EXP-Counter) (commit
> `b13300e7a10f512af15e0d362f38c6fc90032062` and the published jar `2.7` for 26.4.1, MIT). It is not
> made by, endorsed by, or affiliated with the upstream author or Mojang Studios. It was written new
> in Blood after the behaviour of the upstream mod.

## Options

In the mod's settings screen: show each counter, its colour (a number, `16776960` is yellow) and its
place.

## Differences to know

- The counters stay above the experience bar also when the locator bar takes its place. The option to
  turn that off is missing, because the mod cannot tell which of the two bars is shown.
- In Creative they are not shown. The original also shows them there while the locator bar is up.
- On any horse, donkey, mule, camel or nautilus they are hidden for the jump bar, also before it is
  saddled.

[`PARITY.md`](./PARITY.md) has the full comparison.

## Better than the original

- **No point goes missing.** The original cuts the fraction off and can show one point too few. Here
  the value is rounded.
- **Nothing is built each frame.** The original makes new texts every frame. Here they are made only
  when your experience changes.

## Install

In the Marrow launcher, or `marrow add expcounter`.

## Status

Tested with the Marrow test host and a short fuzz run. Its in-game test, [`tests/e2e/expcounter.json`](./tests/e2e/expcounter.json), passes in the real Minecraft 26.4.1.

```
marrow test .
```

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Translations from the original mod: MIT ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM),
  [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
