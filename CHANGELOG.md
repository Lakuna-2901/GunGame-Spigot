# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([tim03we/GunGame-Spigot](https://github.com/tim03we/GunGame-Spigot)) and in this fork's git history.

## [1.0-lakuna.2] — 2026-12-03

Unofficial port of [tim03we/GunGame-Spigot](https://github.com/tim03we/GunGame-Spigot) to Paper 1.21.1 / Java 21. License: GPL-3.0 (unchanged from the original).

### Port changes
- Maven build added (original layout kept); Paper API 1.21.1; Java 21.
- Kit definitions converted from numeric item IDs to Material names; the water check was modernised.
- 1.0-lakuna.2: fixed an UnknownFormatConversionException when a chat message contained '%'.

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
