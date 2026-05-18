# Changelog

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
- Added a login message explaining Penalty Ball behavior
- Added English and French translations
- Added a default config file

### Notes

- Penalty Balls throw one visible ball, but consume 3 items total
- If a Penalty Ball successfully captures a Pokémon, 1 ball is refunded after the configured delay
- Premier Ball is translated as Honor Ball in French
