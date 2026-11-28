# Changelog

## 0.1.1 - 2026-11-28

### Fixed

- The black keys sit between the white keys again. Prusa Connect
  0.1.0-beta.2 draws its pages denser, which shrank the keys and left the
  black ones off their places and past the end of the keyboard.

## 0.1.0 - 2026-11-18

### Added

- A **Keys** tab on every printer's page. Each key plays one `M300` on the
  printer's buzzer, from the on-screen keys, the computer keyboard or a MIDI
  keyboard. The keys lock while the printer is offline, busy or printing.
