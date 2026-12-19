# Dragonflight UI Forever - Luna

This repository contains **Dragonflight UI Forever - Luna**, a standalone UI addon
for WoW: Forever (Camelot), using Luna artwork and appearance controls.

## Install

Copy only the `DragonflightUI` folder into the WoW: Forever client's
`Interface/AddOns` folder, then fully exit and restart the client.
The flavor-specific TOCs target interfaces `16002` (Forever 1.60.2) and `16001` (1.60.1) and use Blizzard's `Camelot`
game-type suffix.

On Windows, the installed folder is typically under:

```text
World of Warcraft\_forever_\Interface\AddOns
```

Enable **Dragonflight UI Forever - Luna** at character select. Its bare,
Forever, and Camelot manifests all target the Forever client in this package.

## Release ZIP

Run `python tools/package_forever.py --output-dir <output-directory>` from the
repository root to build `Dragonflight UI Forever - Luna 1.2.4.zip`. The builder
includes only the `DragonflightUI` folder, its Forever runtime, required libraries,
artwork and notices. It verifies the archive, manifest references and asset hashes.

For CurseForge's automatic packaging, use the repository-root `.pkgmeta` and
select tagged commits. It places `DragonflightUI` directly at the ZIP root and
excludes development tools and unused Classic code. Only the three Forever
manifests are present in this repository so automatic version detection targets
Forever 1.60.2 (and still 1.60.1). The Classic manifests remain in the original Classic repository.
Push a version tag such as `V1.2.4` after committing the release changes.

## Compatibility notes

Dragonflight UI Forever - Luna 1.2.4 uses the bundled Luna artwork with a complete visual layer
for player, target, focus, pet and target-of-target frames. Native secure unit
buttons and unit-data controllers remain active. Opaque health/power values and
native text are forwarded directly to rendering widgets that accept them; they
are never formatted, calculated or saved by Luna.

The separate **Luna Classic** character layout arranges three central action-bar
rows, two side grids, unit frames, minimap, bags and micro menu. Existing layouts
and Classic profiles are retained. Use `/df classic` to reapply the reference
layout, `/df` for appearance, and **Esc > Edit Mode** or `/editmode` for the Luna
HUD editor with native Save/Revert and layout storage.

The minimap uses Luna's round mask, gold cardinal arrows and zoom buttons.
Native panel chrome also receives Luna artwork, including load-on-demand
Forever panels. `/df windows` opens a window catalog with secure native click
shortcuts. Features missing or locked in the client remain unavailable there.

Open **Esc > Edit Mode** and click a highlighted extra flyout. Its attached
settings pane controls name, direction, size, position, shortcut and twelve
action slots. Drag a highlight to move it. Disabled flyouts are shown there for
selection and activation. `/df flyouts` enters the same HUD selection flow.
Spells, items, toys, mounts, macros and equipment sets can be dragged into slots.
Changes are saved per character. Mage and warlock presets use known class spells.

Patchnotes with a selectable Discord invite appear once per account after each
Forever version update. `/df patchnotes` or `/df discord` reopens the window;
click the invite and press Ctrl+C to copy it.

Lua 5.1 regression fixtures cover startup, secure handler preservation, opaque
value forwarding, layout copying, editor behavior and panel restoration.
These do not emulate the WoW taint engine; live client checks
are also necessary. Classic replacement aura headers remain outside the Forever
runtime; the extra flyouts use their own Forever implementation.

## Origins and licenses

- DragonflightUI Luna is based on [Fatex04/Dragonflight-UI-Classic---Luna](https://github.com/Fatex04/Dragonflight-UI-Classic---Luna).

The `DragonflightUI` directory keeps its license, notices and attribution records.
