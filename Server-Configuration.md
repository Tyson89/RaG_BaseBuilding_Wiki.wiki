# Server Configuration

RaG BaseBuilding generates its configuration under the server profile at:

```text
RaG_Core/Configs/RaG_BaseBuilding/RaG_BaseBuilding.json
```

Boolean settings use `0` for disabled and `1` for enabled.

> [!IMPORTANT]
> Stop the server and back up the working file before editing it. Do not change `Version` or rename keys. Validate the JSON before restarting the server.

## Complete default configuration

```json
{
    "Version": 2,
    "DisableAllDamage": 0,
    "DisableDamageButDoors": 1,
    "DisableDismantle": 0,
    "DisableCraftVanillaFence": 1,
    "DisableCraftVanillaWatchtower": 1,
    "BaseCanAttachXmasLights": 1,
    "BaseInfiniteLifetime": 0,
    "BaseBuildAnywhere": 1,
    "FlagBuildAnywhere": 1,
    "EnableHideShowInventory": 1,
    "ReturnKitAfterBuilt": 0,
    "EnableBuildHatchLadder": 1,
    "EnableAttachPortableGasLamp": 1,
    "BaseBuildTime": 8.0,
    "BaseDismantleTime": 15.0,
    "BaseBuildToolDamage": 1.0,
    "BaseDismantleToolDamage": 3.0,
    "BaseDestroyToolDamage": 50.0,
    "ToolDamageOnVanillaLockDestroy": 150.0,
    "HologramRotationSpeed": 0.10000000149011612,
    "DisableAllRaGBBKitCrafting": 0,
    "EnableBookKitCrafting": 1,
    "PlanksPerKitCraft": 4.0,
    "NailsPerKitCraft": 10.0,
    "BaseBuildTools": [
        "Hatchet"
    ],
    "BaseDismantleTools": [
        "Hatchet"
    ],
    "BaseDestroyTools": [
        "SledgeHammer"
    ],
    "PartCosts": [
        {
            "Part": "Pillar",
            "NAILS": 5.0,
            "PLANKS": 5.0,
            "LOGS": 1.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "Wall",
            "NAILS": 25.0,
            "PLANKS": 10.0,
            "LOGS": 4.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "DoorFrame",
            "NAILS": 20.0,
            "PLANKS": 10.0,
            "LOGS": 4.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "Door",
            "NAILS": 5.0,
            "PLANKS": 5.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "HatchFrame",
            "NAILS": 20.0,
            "PLANKS": 10.0,
            "LOGS": 4.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "HatchDoor",
            "NAILS": 5.0,
            "PLANKS": 5.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "HatchStaircase",
            "NAILS": 20.0,
            "PLANKS": 10.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "HatchLadder",
            "NAILS": 10.0,
            "PLANKS": 5.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "GateFrame",
            "NAILS": 20.0,
            "PLANKS": 10.0,
            "LOGS": 2.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "GateDoorLeft",
            "NAILS": 10.0,
            "PLANKS": 10.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "GateDoorRight",
            "NAILS": 10.0,
            "PLANKS": 10.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "GateLeftFrame",
            "NAILS": 20.0,
            "PLANKS": 10.0,
            "LOGS": 1.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "GateLeftDoor",
            "NAILS": 10.0,
            "PLANKS": 10.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "GateRightFrame",
            "NAILS": 20.0,
            "PLANKS": 10.0,
            "LOGS": 1.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "GateRightDoor",
            "NAILS": 10.0,
            "PLANKS": 10.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "WindowBigFrame",
            "NAILS": 25.0,
            "PLANKS": 10.0,
            "LOGS": 4.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "WindowBig",
            "NAILS": 5.0,
            "PLANKS": 5.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "WindowSmallFrame",
            "NAILS": 25.0,
            "PLANKS": 10.0,
            "LOGS": 4.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "WindowSmall",
            "NAILS": 5.0,
            "PLANKS": 5.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "AngledRoof",
            "NAILS": 25.0,
            "PLANKS": 15.0,
            "LOGS": 4.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "AngledRoofEndLeft",
            "NAILS": 5.0,
            "PLANKS": 5.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "AngledRoofEndRight",
            "NAILS": 5.0,
            "PLANKS": 5.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "Floor",
            "NAILS": 25.0,
            "PLANKS": 10.0,
            "LOGS": 2.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "Ramp",
            "NAILS": 15.0,
            "PLANKS": 10.0,
            "LOGS": 2.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "Ceiling",
            "NAILS": 25.0,
            "PLANKS": 10.0,
            "LOGS": 2.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "StairCase1",
            "NAILS": 60.0,
            "PLANKS": 15.0,
            "LOGS": 2.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "StairCase2",
            "NAILS": 60.0,
            "PLANKS": 20.0,
            "LOGS": 2.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "Stairs",
            "NAILS": 15.0,
            "PLANKS": 10.0,
            "LOGS": 2.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "Foundation",
            "NAILS": 30.0,
            "PLANKS": 15.0,
            "LOGS": 4.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "LowWall",
            "NAILS": 15.0,
            "PLANKS": 5.0,
            "LOGS": 2.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "WoodStorageFloor",
            "NAILS": 10.0,
            "PLANKS": 5.0,
            "LOGS": 1.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "WoodStorageFrame",
            "NAILS": 10.0,
            "PLANKS": 5.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "WoodStorageRoof",
            "NAILS": 10.0,
            "PLANKS": 5.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "SingleDoorFrame",
            "NAILS": 20.0,
            "PLANKS": 10.0,
            "LOGS": 2.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "SingleDoor",
            "NAILS": 5.0,
            "PLANKS": 5.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "Ladder",
            "NAILS": 10.0,
            "PLANKS": 5.0,
            "LOGS": 0.0,
            "METALSHEETS": 0.0
        },
        {
            "Part": "MetalDoor",
            "NAILS": 5.0,
            "PLANKS": 0.0,
            "LOGS": 0.0,
            "METALSHEETS": 5.0
        }
    ],
    "CraftToggles": [
        {
            "Kit": "CeilingKit",
            "ENABLED": 1
        },
        {
            "Kit": "DoorKit",
            "ENABLED": 1
        },
        {
            "Kit": "FloorKit",
            "ENABLED": 1
        },
        {
            "Kit": "FoundationKit",
            "ENABLED": 1
        },
        {
            "Kit": "GateKit",
            "ENABLED": 1
        },
        {
            "Kit": "GateLeftKit",
            "ENABLED": 1
        },
        {
            "Kit": "GateRightKit",
            "ENABLED": 1
        },
        {
            "Kit": "HatchKit",
            "ENABLED": 1
        },
        {
            "Kit": "LowWallKit",
            "ENABLED": 1
        },
        {
            "Kit": "PillarKit",
            "ENABLED": 1
        },
        {
            "Kit": "RampKit",
            "ENABLED": 1
        },
        {
            "Kit": "RoofKit",
            "ENABLED": 1
        },
        {
            "Kit": "SingleDoorKit",
            "ENABLED": 1
        },
        {
            "Kit": "SmallWindowKit",
            "ENABLED": 1
        },
        {
            "Kit": "Staircase2Kit",
            "ENABLED": 1
        },
        {
            "Kit": "StaircaseKit",
            "ENABLED": 1
        },
        {
            "Kit": "StairsKit",
            "ENABLED": 1
        },
        {
            "Kit": "StepLadder",
            "ENABLED": 1
        },
        {
            "Kit": "WallKit",
            "ENABLED": 1
        },
        {
            "Kit": "WindowKit",
            "ENABLED": 1
        },
        {
            "Kit": "WoodStorageKit",
            "ENABLED": 1
        }
    ]
}
```

## Damage and dismantling

| Setting | Default | Explanation |
| --- | ---: | --- |
| `Version` | `2` | Configuration schema version. Do not edit it. |
| `DisableAllDamage` | `0` | Makes all RaG BaseBuilding structures immune to damage when enabled. |
| `DisableDamageButDoors` | `1` | Disables structure damage while leaving doors damageable. Avoid combining this with `DisableAllDamage` unless the broader protection is intentional. |
| `DisableDismantle` | `0` | Prevents players from dismantling RaG BaseBuilding parts. |
| `DisableCraftVanillaFence` | `1` | Disables the vanilla fence crafting recipe. |
| `DisableCraftVanillaWatchtower` | `1` | Disables the vanilla watchtower crafting recipe. |

## Placement, lifetime, and attachments

| Setting | Default | Explanation |
| --- | ---: | --- |
| `BaseCanAttachXmasLights` | `1` | Allows Christmas lights on supported base parts. |
| `BaseInfiniteLifetime` | `0` | Prevents RaG BaseBuilding structures from expiring through normal lifetime cleanup. |
| `BaseBuildAnywhere` | `1` | Enables relaxed placement for RaG BaseBuilding kits. |
| `FlagBuildAnywhere` | `1` | Enables relaxed placement for the flag. |
| `EnableHideShowInventory` | `1` | Enables the action used to hide or show supported storage inventories. |
| `ReturnKitAfterBuilt` | `0` | Returns the kit after its structure has been built. |
| `EnableBuildHatchLadder` | `1` | Enables construction of the hatch ladder. |
| `EnableAttachPortableGasLamp` | `1` | Allows portable gas lamps on supported parts. |
| `HologramRotationSpeed` | `0.10000000149011612` | Rotation increment or speed used while positioning a placement hologram. |

## Action time and tool wear

| Setting | Default | Explanation |
| --- | ---: | --- |
| `BaseBuildTime` | `8.0` | Time required for a build action. |
| `BaseDismantleTime` | `15.0` | Time required for a dismantle action. |
| `BaseBuildToolDamage` | `1.0` | Damage applied to the tool by a build action. |
| `BaseDismantleToolDamage` | `3.0` | Damage applied to the tool by a dismantle action. |
| `BaseDestroyToolDamage` | `50.0` | Damage applied to the tool by a destroy action. |
| `ToolDamageOnVanillaLockDestroy` | `150.0` | Tool damage applied when destroying a vanilla lock. |

## Kit crafting

| Setting | Default | Explanation |
| --- | ---: | --- |
| `DisableAllRaGBBKitCrafting` | `0` | Disables every RaG BaseBuilding kit crafting recipe. |
| `EnableBookKitCrafting` | `1` | Enables the book-based kit crafting option. |
| `PlanksPerKitCraft` | `4.0` | Wooden planks required to craft a kit. |
| `NailsPerKitCraft` | `10.0` | Nails required to craft a kit. |

## Tool lists

The following arrays contain DayZ item class names. Add or remove class names to control which tools can perform each action. Class names must be spelled exactly.

| Array | Purpose | Default entry |
| --- | --- | --- |
| `BaseBuildTools` | Tools allowed to build parts. | `Hatchet` |
| `BaseDismantleTools` | Tools allowed to dismantle parts. | `Hatchet` |
| `BaseDestroyTools` | Tools allowed to destroy parts. | `SledgeHammer` |

## Part costs

Each object in `PartCosts` controls one internal construction stage:

- `Part` is the internal part identifier. Do not rename it.
- `NAILS`, `PLANKS`, `LOGS`, and `METALSHEETS` are the required material amounts.
- Use `0.0` when a material is not required.

The defaults are summarized on [Construction materials](Construction-Materials).

## Craft toggles

Each object in `CraftToggles` controls one kit recipe:

- `Kit` is the internal recipe identifier. Do not rename it.
- `ENABLED` uses `1` to enable the recipe and `0` to disable it.

`DisableAllRaGBBKitCrafting` disables the complete group; use individual `CraftToggles` entries when only selected recipes should be unavailable.
