All settings live in **`config/cofh/thermalharvest.cfg`**. The file is created on the first launch.
They can also be changed in the game: **Mods → Thermal Harvester → Config**. Changes made there apply right away.
After editing the file by hand, restart the game (or the server).

On a server, the server's file is the one that counts. The fertilizer list is sent to each player on login, so the
GUI and JEI/HEI always match the server. The `Client` section is the only one each player sets for themselves.

Only settings that do not change how the machine works are configurable. The area, scan speed, energy storage,
tank, fertilizer storage and the augment bonuses are fixed and match the item descriptions. Energy storage, input
rate and the number of augment slots per level come from Thermal Expansion's own config, so the Crop Harvester
follows the same rules as the other TE machines in your pack.

## Energy

| Option | Default | Range | What it does |
|---|---|---|---|
| `EnergyPerCheck` | 5 | 1–50 | RF per checked column (3 blocks tall) |
| `EnergyPerHarvest` | 200 | 50–1000 | RF per harvested crop or removed weed |

## Harvesting

| Option | Default | What it does |
|---|---|---|
| `BreakParticles` | true | Show break particles and play the sound when a crop is harvested |
| `NetherWartOnSoulSand` | false | Also harvest and replant Nether Wart planted on soul sand |
| `RemoveIC2Weeds` | true | Remove weeds from IC2 crop sticks |
| `Blacklist` | empty | Blocks the machine must never touch, one registry name per line, for example `minecraft:wheat` |

## Fertilizer

| Option | Default | What it does |
|---|---|---|
| `IC2Nutrients` | true | Refill nutrients of IC2 crop sticks from the fertilizer storage |
| `Fertilizers` | see below | List of accepted fertilizers |

### Fertilizer list

Each line is `modid:item:meta=speed,cycles`:

* **speed**: growth speed, 2 means twice as fast (2–8);
* **cycles**: how many growth cycles one item adds to the storage (1–1024). One cycle is spent per extra growth step.

Default list:

```
minecraft:dye:15=2,64
thermalfoundation:fertilizer:0=2,64
thermalfoundation:fertilizer:1=3,128
thermalfoundation:fertilizer:2=4,192
ic2:crop_res:2=2,64
forestry:fertilizer_compound:0=2,64
forestry:fertilizer_bio:0=2,32
```

Lines for items from mods that are not installed are ignored.
A line with a mistake is skipped and reported in the game log. Numbers outside the limits are brought to the nearest limit, with a warning in the log.

## Irrigation

| Option | Default | Range | What it does |
|---|---|---|---|
| `IC2HydrationTarget` | 200 | 0–200 | Water level IC2 crop sticks are kept at while irrigation works (0 turns IC2 watering off) |

## Client

These are set by each player and are not taken from the server.

| Option | Default | Range | What it does |
|---|---|---|---|
| `ZoneHighlightOpacity` | 0.16 | 0.05–0.6 | Opacity of the area highlight (zone button in the GUI) |
| `ZoneHighlightAnimated` | true | | Slowly move the stripes of the area highlight |
