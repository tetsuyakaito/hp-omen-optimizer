# HP OMEN Optimizer

A proposed Windows 11 tray app written in Rust for switching between battery life, everyday use, and gaming on HP OMEN laptops.

**Project status** — Design stage. This repository contains the product idea. There is no executable to download yet.

## The problem

Unplugging a gaming laptop can mean changing the Windows power plan, lowering the display refresh rate, and checking whether the dedicated GPU is still active. I want to do that from one tray menu and see whether the changes actually save battery.

## The first version

| Profile | Intended behavior |
| --- | --- |
| Eco | Prefer 60 Hz when available, reduce CPU boost, and allow a configurable frequency ceiling. |
| Balanced | Keep everyday apps responsive and use the owner's preferred refresh rate. |
| High Performance | Remove the app's CPU ceiling and offer the panel's highest supported refresh rate. |

The tray menu would show the active profile, available refresh rates at the current resolution, and total battery discharge in watts. Users could choose a profile manually or opt in to separate preferences for battery and AC power.

## How I'll test it

The first target is an HP OMEN 16 with a Ryzen 9 8940HX and RTX 5070 Laptop GPU. I'll compare idle, browsing, and local video playback at matched brightness, tracking battery energy used, responsiveness, and dropped frames. I'll also measure the overhead of leaving the utility in the tray.

## Hardware support

Start with Windows power and display controls. Add HP fan curves, keyboard lighting, and graphics switching only after verifying each feature on the relevant motherboard and firmware. Keep firmware controls disabled on unknown boards and provide a way to restore previous settings.

Longer term, the Windows controls could support other laptop brands through separate hardware modules.

## Inspiration

[Ohman](https://github.com/P4R1H/ohman), [G-Helper](https://github.com/seerge/g-helper), and [OmenCore](https://github.com/theantipopau/omencore) inspired this project.

Independent community project. Unaffiliated with HP.
