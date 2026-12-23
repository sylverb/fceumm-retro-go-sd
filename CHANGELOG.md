# Changelog

## [v1.0.0]

### Added

- ROM flash-cache can be cancelled with B.

### Changed

- Default LCD mode is RGB565 again (Full-scale average filter like v1.4.1).

### Fixed

- Nothing.

### Install

- Unzip the release archive onto the SD card root (`cores/fceumm.bin`).
- Place ROMs/FDS/NSF/UNIF under `/roms/nes/` (extensions: `nes ines fds nsf unf unif`).
- Place FDS bios under `/bios/nes/disksys.rom` to play FDS games.
- Requires firmware whose ABI matches `SDK_VERSION` in this repository.
