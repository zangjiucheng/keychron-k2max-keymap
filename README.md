# Keymap-Keychron K2 Max VimNav+CapsSym

Custom keymap assets for a **Keychron K2 Max ANSI RGB** keyboard, centered on a Vim-style navigation workflow:

- `Space (hold)` -> NAV layer
- `Caps Lock (hold)` -> SYM layer

This repo stores the exported keymap, firmware metadata, and a usage tutorial.

## Files

- `Keymap-K2Max-VimNav+CapsSym-LeftLayout.json`: main custom keymap export (import this into Keychron Launcher / VIA-compatible UI for K2 Max).
- `k2_max_ansi_rgb_v1.0.0_2404241200.json`: keyboard definition JSON (layout/menu metadata).
- `k2_max_ansi_rgb_v1.1.1_2504231132.bin`: firmware binary snapshot kept for reference/restore.
- `tutorial.md`: detailed workflow guide and training notes (Chinese).

## Quick Start

1. Connect your K2 Max by cable.
2. Open **Keychron Launcher** (or your K2 Max keymap tool).
3. Back up current keymap first (export JSON).
4. Import `Keymap-K2Max-VimNav+CapsSym-LeftLayout.json`.
5. Test key behavior before daily use.

## Layer Summary

Base ideas from `tutorial.md`:

- `Space` tap = Space, hold = NAV
- `Caps Lock` tap = Caps Lock, hold = SYM

NAV highlights:

- `H J K L` -> Left/Down/Up/Right
- `N / M` -> Page Down / Page Up
- `U / O` -> Home / End
- `P` -> Delete

SYM highlights (left-hand focused symbols):

- Brackets/parens: `[ ] { } ( ) < >`
- Operators: `= + - _ * & !`
- Coding/LaTeX helpers: `\`, `#`, `$`, `%`, `^`, `@`, `;`, `:`, `'`, `"`

## Notes

- This repo is specific to **Keychron K2 Max ANSI RGB** (`vendorId: 0x3434`, `productId: 0x0A20`).
- Firmware and keymaps are model-specific. Do not flash or import on other keyboard models.
- Keep your own backup export before making changes.
