> [!WARNING]
> **Kora Framework is in alpha and actively being developed.**
>
> This resource is a work in progress. Features may be incomplete or unstable,
> and APIs, configuration, and behavior may change. It is not ready for production use.
>
> **Help shape Kora:** try it out, share feedback, report bugs through this
> repository’s Issues, and contribute improvements through pull requests.

# kora_newsjob
Weazel News job: garage, equipment shop and camera/microphone items.

## Install

1. Install with the [Kora installer](https://github.com/KoraFiveM/kora-installer) or the [txAdmin recipe](https://github.com/KoraFiveM/txAdminRecipe), or copy this folder into your `resources` directory.
2. Make sure its dependencies start first: `kora_lib`, `kora_core`, `kora_target`, `kora_inventory`, `kora_vehiclekeys`.
3. Add `ensure kora_newsjob` to your `server.cfg`. A `news` job must exist in `kora_core`, and the camera and microphone items (`Config.VehicleItems`) must exist in your inventory.

## Configuration

Edit `config.lua`: `Config.UseableItems` (usable items, or commands when `false`), `Config.Locations` (garage, helicopter pad, shop and interior coordinates, plus the vehicle lists) and `Config.VehicleItems` (the equipment items).

# License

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

# Documentation

See `docs/index.md` for the documentation map: installation, how to use, configuration, garage, equipment, events and troubleshooting.
