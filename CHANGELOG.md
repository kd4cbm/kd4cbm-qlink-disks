# Changelog

All notable changes to these disk images. Newest first. Versions follow [Semantic Versioning](https://semver.org/):
public releases are `vMAJOR.MINOR.PATCH`, with `-beta.N` for pre-releases. Every version is a git tag; public versions also have
a GitHub Release with the images and checksums.

## [Unreleased]
- Nothing yet.

## [v1.0.0-beta.2] - 2026-10-31 - Public Release Beta 2
Puzzler arrives: the Q-Link word-puzzle game show, on the Ultimate D81 and in the user-port set. The server side went live on
2026-10-31 (server rev15), so Puzzler is playable as soon as you have these disks.
### Added
- **Puzzler on the Ultimate D81** (`ultimate/` and `vice/`): hold C= and press F1 on People Connection for Super-Q, then
  F7 > **Play Puzzler**. The Puzzler Lounge (chat, contestant design and trading, leader boards) and the studios (games for up to
  four players, watchers welcome, private studios by name). No disk swaps. Moving between the lounge and a studio takes about
  25 seconds.
- **`qlink-puzzler.d64`** in the user-port set: the original Puzzler disk (Super-Q plus Puzzler, unchanged archive copy). Insert
  it when Super-Q asks for its disk, then choose Play Puzzler from Super-Q's menu.
- **`vice/`**: the D81 for the VICE emulator (manual dial) and its pre-filled 2 MB REU image, with the VICE settings in
  `vice/README.md`. Added to the repository after the Beta 1 tag; now part of a release.
### Changed
- The Ultimate and VICE D81s: Puzzler's 1541 fast loader is replaced by one that reads the 1581 with the normal disk routines
  (Puzzler's lounge and studio programs are unchanged). **Save Contestant Information** now checks that the new contestant file
  fits before it replaces the old one; on a full disk it says "There is not enough room on the disk to save the contestants."
  and leaves your saved contestants as they were (on the original disk a full disk lost them). The D81 has 12 blocks free.
- The user-port set's README and checksums list `qlink-puzzler.d64`.
### Fixed
- Super-Q on the Ultimate and VICE D81s: screens outside the first video bank showed
  garbage with this modem, because Super-Q's bank switching relied on the user-port driver. Super-Q's own screens never used
  another bank, so nothing looked wrong before Puzzler; Puzzler's lounge does.
### Unchanged
- The client, games, casino and Club Caribe on the D81 are the Beta 1 build; only file positions changed to make room for Puzzler.
  **Upgrading:** your account lives on your Beta 1 working copy, and a fresh copy of the new D81 starts without one. There is no
  tool yet to move an account onto the new disk; until there is, you can register a new screen name on the new copy, and keep
  your Beta 1 copy for your old one (it has everything except Puzzler).
- The user-port D64s other than `qlink-puzzler.d64` are byte-identical to Beta 1.
### Known issues
- After Super-Q > Return to Q-Link (or leaving Puzzler), the main menu does not show the `C=+F1: Super-Q` line; C= + F1 still
  works. Beta 1 promised a fix in this beta; it was not done in time.
- VICE 3.10 on macOS may not connect to the server with the VICE settings (Windows works); still being looked into.

Tested in VICE (1581, SwiftLink at `$DE00`, REU) against a copy of the server: sign-on, Super-Q, every Puzzler path (lounge,
studios, a game, contestant trade, private studio, saving contestants, a refused save on a full disk, all the ways out), Club
Caribe, the casino, Four in a Row between two D81 players. Built from the KD4CBM build tree `dev/reu-store` at `11ccd7b`
(set stamp `QLULT-11ccd7b2b`).

### After Beta 1 (no change to the Beta 1 tag)
- The `v1.0.0-beta.1` release page also carries the user-port set as one zip and the VICE images, and was made the **Latest**
  release so the releases page leads every C64 to the current disks. The old `v1` release (2026-10-19 set) stays as it was,
  marked superseded.

## [v1.0.0-beta.1] - 2026-10-23 - Public Release Beta 1
The first public release. For the Commodore 64 Ultimate: one D81 image with everything.
### Added
- **Super-Q on the Ultimate D81**: hold C= and press F1 on People Connection; the main menu says `C=+F1: Super-Q`. Super-Q's
  Return to Q-Link comes back to the main menu.
### Changed
- `ultimate/qlink-ultimate-swiftlink-de00.d81` (and its optional `-16mb.reu`) is now **the** Ultimate image: the client, both game
  disks, RabbitJack's Casino, Club Caribe and Super-Q, no disk swaps. The per-disk SwiftLink images of the tester betas stay in
  `ultimate/` for testers; the user-port set is unchanged.
### Known issues
- After Super-Q > Return to Q-Link, the main menu does not show the `C=+F1: Super-Q` line (C= + F1 still works).

Built from the KD4CBM build tree `dev/reu-store` at `24cf9da` (set stamp `QLULT-24cf9da76`).

## Tester betas (before the public release)
These were for the beta testers. Each is a tag (`tester-beta.N`); the images of each are in that tag.

### tester-beta.6 - 2026-10-23 (`56a5263`)
- New: `ultimate/qlink-ultimate-swiftlink-de00.d81`, the client, both game disks, RabbitJack's Casino and Club Caribe (both sides)
  on one 1581 image with the REU store; Club Caribe's fast disk code ported to the 1581. Optional
  `ultimate/qlink-ultimate-swiftlink-de00-16mb.reu` (pre-filled REU store for REU Size 16 MB).

### tester-beta.5 - 2026-10-21 (`96b4abd`)
- Club Caribe side 1 works on the real C64 Ultimate (polled send; a 1986 sequence-number bug fixed). Quit key is SHIFT + RUN/STOP.

### tester-beta.4 - 2026-10-21 (`0b6a2a0`)
- Club Caribe side 1: a dropped connection no longer freezes it on leaving ("Connection lost." after about 50 seconds).

### tester-beta.3 - 2026-10-20 (`4369807`)
- New: Club Caribe side 1 for the SwiftLink. Client and casino: two latent raster fixes.

### tester-beta.2 - 2026-10-20 (`8e04c76`)
- Clients: fix for the random freeze at the main menu after sign-on.

### tester-beta.1 - 2026-10-20 (`3c46119`)
- New: `ultimate/`, disks for the Ultimate's SwiftLink-type modem interface (ACIA at `$DE00`) with a pre-configured client.

### v1 - 2026-10-19 (`d4bfbf1`)
- The first tester disk set: the original user-port disks (client, games, casino, Super-Q, Club Caribe), sanitized. This tag
  predates the version scheme above; it is kept as it is.
