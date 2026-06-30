# Nemessix Emulator

**Nemessix** is a personal downstream fork of [Azahar](https://github.com/azahar-emu/azahar), an open-source Nintendo 3DS emulator based on Citra.

The name combines the maintainer identity `VincentAdamNemessisX` with a distinct downstream brand. This fork keeps the upstream Azahar/Citra/Lime3DS lineage and license notices intact while using separate branding, application identifiers, and release channels. It is not affiliated with or endorsed by the Azahar, Citra, Lime3DS, Monster Hunter, Capcom, or Nintendo projects.

## Current downstream focus

- Keep local macOS builds playable with the Vulkan/custom-texture fixes used by this branch.
- Carry the macOS startup restoration fix that disables AppKit persistent-state crash prompts before Qt starts.
- Maintain independent Nemessix app identity across desktop Linux, macOS, Windows resources, and Android package IDs.

## License and attribution

Nemessix is distributed under the GNU GPL v2.0 or later, following Azahar's licensing terms. See [license.txt](license.txt) for the full license text and bundled asset license notes.

Nemessix is based on Azahar, which was created from PabloMK7's Citra fork and Lime3DS. Original upstream links:

- Azahar: https://github.com/azahar-emu/azahar
- Citra historical project lineage is preserved through upstream notices.
- Lime3DS project lineage is preserved through upstream notices.

## Building

Use the upstream Azahar build instructions unless this downstream fork documents a platform-specific override.

- Desktop executable name: `nemessix`
- macOS bundle name: `Nemessix.app`
- Linux desktop ID: `io.github.vincentadamnemessisx.Nemessix`
- Android application ID: `io.github.vincentadamnemessisx.nemessix`

No games, firmware, keys, or copyrighted console files are included.
