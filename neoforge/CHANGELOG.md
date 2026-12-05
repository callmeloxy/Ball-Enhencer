# Changelog

## 1.1.0

### Summary

Ball Enhancer is now available on NeoForge, and each file supports Cobblemon 1.6.1, 1.7.3 and 1.8.x on Minecraft 1.21.1

### Added

- Added NeoForge support

### Changed

- Updated Fabric Loader to 0.17.2 and Fabric API to 0.116.6+1.21.1
- Cobblemon is now a required dependency (1.6.1 up to, but not including, 1.9)
- Renamed the mod files to `ballenhancer-fabric-1.21.1-1.1.0.jar` and `ballenhancer-neoforge-1.21.1-1.1.0.jar`

### Notes

- Tested with Cobblemon 1.6.1, 1.7.3 and 1.8.4 on Fabric and NeoForge
- Remove the old `BallEnhancer-1.0.2.jar` before installing the new file
- Existing worlds and items are kept
- `extraConsumeAmount` accepts `0`: only the thrown ball is consumed, but -- balls then lose their catch rate compensation, and the success refund makes the catch free unless `refundAmount` is set to `0`
