# RaG BaseBuilding

RaG BaseBuilding adds a modular construction system to DayZ: 21 craftable kits, snap-point placement, configurable material costs, doors and gates, floor hatches, storage, attachments, and admin build tools.

RaG Core is a hard dependency. Load `RaG_Core` before `RaG_BaseBuilding` on both the client and server.

## Player guides

- [Getting started](Getting-Started) - craft, place, and build your first part.
- [Building parts and class names](Building-Parts-and-Class-Names) - all craftable kits and the types of structures they create.
- [Book crafting](Book-Crafting) - select and craft kits through the BaseBuilding Book.
- [Construction materials](Construction-Materials) - material cost for every construction stage.
- [Attachments and storage](Attachments-and-Storage) - locks, camouflage nets, lights, barbed wire, lamps, and inventory visibility.
- [Locks, damage, and raiding](Locks-Damage-and-Raiding) - supported lock systems and server damage rules.

## Server guides

- [Server setup](Server-Setup) - dependency, load order, generated files, economy guidance, and troubleshooting.
- [Server configuration](Server-Configuration) - every `RaG_BaseBuilding.json` setting explained.
- [RaG Core configuration](https://github.com/Tyson89/RaG_Core_Wiki/wiki/Server-Configuration) - shared logging and framework settings.
- [Credits and permissions](Credits-and-Permissions) - project history and usage rules.

## What the source currently supports

- Vanilla Combination Locks on completed doors, gates, and the floor hatch.
- Conditional Codelock Mod integration when that mod is loaded.
- Conditional BreachingCharge compatibility.
- Openable doors, gates, windows, and floor hatches; open structures are restored closed after restart.
- Optional Christmas lights on supported parts and a portable gas lamp on the ceiling / flat roof.
- Camouflage nets and barbed wire on model-specific attachment slots.
- Hide/show actions for supported attachment and storage inventories.
- Configurable crafting, material costs, action times, tool wear, placement rules, and damage policy.

Expansion Code Lock is not referenced by the current source and is therefore not claimed as supported here.

## Support the project

[Support RaG Tyson on Ko-fi](https://ko-fi.com/rag_tyson)
