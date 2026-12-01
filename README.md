> [!WARNING]
> **Kora Framework is in alpha and actively being developed.**
>
> This resource is a work in progress. Features may be incomplete or unstable,
> and APIs, configuration, and behavior may change. It is not ready for production use.
>
> **Help shape Kora:** try it out, share feedback, report bugs through this
> repository’s Issues, and contribute improvements through pull requests.

# kora_newsjob

Weazel News job for the Kora framework: garage, equipment shop and camera/microphone items.

## Features

- News garage and helicopter pad with configurable vehicle lists
- Equipment shop
- Camera and microphone items, usable as items or via commands (`Config.UseableItems`)

## Requirements

- `kora_lib`, `kora_core`, `kora_target`, `kora_inventory`, `kora_vehiclekeys`
- A `news` job defined in `kora_core`; the camera and microphone items (`Config.VehicleItems`) must exist in your inventory

## Installation

The normal install path is the [Kora installer](https://github.com/KoraFiveM/kora-installer) or the [txAdmin recipe](https://github.com/KoraFiveM/txAdminRecipe), which installs this resource and orders it correctly. To install manually, copy this folder into `resources` and start it after its dependencies:

```cfg
ensure kora_lib
ensure kora_core
ensure kora_target
ensure kora_inventory
ensure kora_vehiclekeys
ensure kora_newsjob
```

## Configuration

Edit `config.lua`: `Config.UseableItems` (usable items, or commands when `false`), `Config.Locations` (garage, helicopter pad, shop and interior coordinates, plus the vehicle lists) and `Config.VehicleItems` (the equipment items).

## Documentation

See `.workspace/docs/index.md`: installation, how to use, configuration, garage, equipment, events and troubleshooting.

## Credits

Originally derived from the QBCore Framework news job (copyright Joshua Eger and QBCore contributors, GPL-3.0); rewritten for the Kora framework.

## Licence

GPL-3.0, see [LICENSE](LICENSE).

    QBCore Framework
    Copyright (C) 2021 Joshua Eger

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <https://www.gnu.org/licenses/>
