# PagePet

**The reading companion engine for [PagePet Reader](https://github.com/7box-studio/pagepet-reader).**

PagePet is an independent project by 7box-studio. Reading helps a small pixel companion grow. In PagePet Reader, the companion has its own screen with a reading calendar, an adjustable daily goal, and unlockable accessories.

## PagePet in the reader

<p align="center">
  <img src="docs/screenshots/pagepet-en.png" alt="PagePet dragon with a lantern and 3 of 5 pages read today" width="190">
  <img src="docs/screenshots/pagepet-calendar-en.png" alt="Reading calendar with two completed days and a two-day streak" width="190">
  <img src="docs/screenshots/pagepet-accessories-en.png" alt="Accessories with the lantern equipped and the book and glasses locked" width="190">
</p>

These are 528 × 792 screenshots from the PagePet Reader desktop simulator.

## Status

This repository contains a device-independent C++ gameplay core. It validates page turns, tracks reading progress and achievements, derives levels and mood, and encodes a versioned save record. The core is integrated into the 7box-studio PagePet Reader firmware through a thin adapter. Device validation and a stable flashable firmware release are still pending.

PagePet Reader is a separate firmware project built on the [FreeInk SDK](https://github.com/Free-Ink/freeink-sdk). The library stays independent of device storage, display, and input code; those responsibilities belong to the firmware adapter. Firmware updates are required for runtime changes and compatibility fixes, while the companion save remains on the SD card.

PagePet Reader displays the companion in English and Russian. Gameplay saves contain no localized text.

## Code layout

| Part | Responsibility |
| --- | --- |
| `companion_state` | Persistent state and page-turn event types |
| `companion_engine` | Page validation, streaks, achievements, unsaved changes |
| `progression` | Level and mood calculations |
| `state_codec` | Versioned save record and checksum validation |
| `character_art` | Eight 16×16 monochrome character sprites and packed bitmap output |

The character set includes a wanderer, bibliomancer, wizard, archivist, orc,
elf, knight, and the PagePet dragon. The dragon is the default for new saves.
Set `CompanionState::character_class` to select one; the choice
is stored in the existing save record. `renderCharacter()` produces a 16×16
1-bit bitmap that a future firmware screen adapter can scale and display.
Fantasy is the current visual style. The save record also has a separate style
field for a future settings choice such as cute animals; reading progress stays
the same when the artwork changes. Cute animal sprites and a settings screen
have not been implemented.

The gameplay core has no dynamic allocation or firmware dependencies. Device storage, screen rendering, and reader event hooks belong in separate adapters.
The `library.json` manifest lets PlatformIO compile this repository as a
library when it is checked out as a dependency of PagePet Reader.

The current working plan is documented in [`docs/ROADMAP.md`](docs/ROADMAP.md),
and the expected firmware boundary is defined in
[`docs/INTEGRATION_CONTRACT.md`](docs/INTEGRATION_CONTRACT.md).
The PagePet Reader firmware release and web installation gates are described
in [`docs/RELEASE_PIPELINE.md`](docs/RELEASE_PIPELINE.md).

## Run host tests

```sh
g++ -std=c++11 -Wall -Wextra -Werror -Iinclude src/*.cpp tests/companion_engine_test.cpp -o /tmp/pagepet-test
/tmp/pagepet-test
```

PagePet is available as an independent component for PagePet Reader and is not
affiliated with Xteink.

## License

PagePet is available under the [MIT License](LICENSE).
