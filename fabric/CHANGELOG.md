# Changelog

## 1.0.1

### Summary

Recipe consistency update for Ball++ and Ball-- variants, with added support for Honor Ball recipes.

### Fixed

- Fixed Great Ball++ and Great Ball-- recipes to better match the base Great Ball recipe
- Fixed Ultra Ball++ and Ultra Ball-- recipes to better match the base Ultra Ball recipe
- Fixed incorrect material usage in some Ball++ and Ball-- recipes

### Added

- Added crafting recipes for Honor Ball++
- Added crafting recipes for Honor Ball--
- Added alternative Honor Ball++ recipes using regular Honor Balls and a White Apricorn
- Added alternative Honor Ball-- recipes using regular Honor Balls and a White Apricorn

### Improved

- Improved recipe consistency across Ball++ and Ball-- variants
- Improved recipe material logic:
  - Poké Ball uses Copper
  - Great Ball uses Iron
  - Ultra Ball uses Gold
  - Honor Ball uses Copper
- Improved Ball++ recipes by using material blocks
- Improved Ball-- recipes by using the matching base material items

### Notes

- This update does not change the behavior of Ball++ or Ball-- items
- This update only adjusts recipes and adds the missing Honor Ball variants

## 1.0.0

### Summary

Initial release of Ball Enhancer, a Cobblemon addon adding enhanced Poké Ball variants with configurable catch-rate bonuses, penalty variants, refunds, and Cobblemon-style rendering.

### Added

- Added Poké Ball++ and Poké Ball--
- Added Great Ball++ and Great Ball--
- Added Ultra Ball++ and Ultra Ball--
- Added Premier Ball++ and Premier Ball--
- Added configurable catch-rate multipliers
- Added Penalty Ball behavior:
  - consumes 3 balls when thrown
  - refunds 1 ball after a successful capture
  - supports configurable refund delay
- Added clean 2D inventory and hotbar icons
- Added 3D Cobblemon-style models in hand and on the ground
- Added catch-rate tooltip in the Cobblemon style
- Added `/be info` command
- Added `/be reload` command
- Added login message explaining Penalty Ball behavior
- Added English and French translations
- Added default config file

### Notes

- Penalty Balls throw one visible ball, but consume 3 items total
- If a Penalty Ball successfully captures a Pokémon, 1 ball is refunded after the configured delay
- Premier Ball is translated as Honor Ball in French
