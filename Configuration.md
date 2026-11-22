All settings live in **`config/cofh/thermalharvest.cfg`**. The file is created on the first launch.
Restart the game (or the server) after editing it.

On a server, the server's file is the one that counts. The values a player sees in the GUI and in JEI/HEI
(fertilizers, storage, area, scan speed, tank, augment bonuses) are sent to each player on login, so they always
match the server. The `Client` section is the only one each player sets for themselves.

Energy storage, input rate and the number of augment slots per level come from Thermal Expansion's own config,
so the Crop Harvester follows the same rules as the other TE machines in your pack.

## Scanning

| Option | Default | Range | What it does |
|---|---|---|---|
| `ColumnsPerSecondLevel0` … `ColumnsPerSecondLevel4` | 1, 2, 4, 8, 16 | 1–200 | Columns (3 blocks tall) checked per second at each level, from Basic (0) to Resonant (4) |

## Energy

| Option | Default | Range | What it does |
|---|---|---|---|
| `BasePower` | 20 | 10–5000 | Base power at the Basic level. Sets energy storage and input rate; grows with the level like on TE machines |
| `EnergyPerCheck` | 5 | 0–100000 | RF per checked column |
| `EnergyPerHarvest` | 200 | 0–1000000 | RF per harvested crop or removed weed |
| `RangeAugmentEnergyMod` | 25 | 0–500 | Extra energy in percent for each installed Harvest Area Extender |

## Area

| Option | Default | Range | What it does |
|---|---|---|---|
| `BaseRadius` | 1 | 0–16 | Radius at the Basic level (1 = 3×3). Every level and every Harvest Area Extender adds 1 |
| `MaxRadius` | 16 | 1–32 | Upper limit for the radius, whatever the level and augments (16 = 33×33) |

## Harvesting

| Option | Default | What it does |
|---|---|---|
| `BreakParticles` | true | Show break particles and play the sound when a crop is harvested |
| `NetherWartOnSoulSand` | false | Also harvest and replant Nether Wart planted on soul sand |
| `RemoveIC2Weeds` | true | Remove weeds from IC2 crop sticks |
| `Blacklist` | empty | Blocks the machine must never touch, one registry name per line, for example `minecraft:wheat` |

## Fertilizer

| Option | Default | Range | What it does |
|---|---|---|---|
| `Capacity` | 1000 | 64–100000 | Size of the internal fertilizer storage, in growth cycles |
| `RecyclerChancePerAugment` | 20 | 0–100 | Chance in percent not to spend fertilizer, per Fertilizer Recycler |
| `RecyclerChanceMax` | 80 | 0–95 | Upper limit of the total recycler chance |
| `CatalystBonus` | 1 | 0–10 | How much the Growth Catalyst adds to the fertilizer strength |
| `IC2Nutrients` | true | | Refill nutrients of IC2 crop sticks from the fertilizer storage |
| `IC2NutrientCostPer10` | 1 | 0–100 | Storage cycles spent per 10 IC2 nutrient points |
| `Fertilizers` | see below | | List of accepted fertilizers |

### Fertilizer list

Each line is `modid:item:meta=speed,cycles`:

* **speed**: growth speed, 2 means twice as fast;
* **cycles**: how many growth cycles one item adds to the storage. One cycle is spent per extra growth step.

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
A line with a mistake is skipped and reported in the game log.

## Irrigation

| Option | Default | Range | What it does |
|---|---|---|---|
| `TankCapacity` | 10000 | 1000–1000000 | Water tank added by the Irrigation Module, in mB |
| `TicksPerMbPerBlock` | 400 | 1–72000 | Every watered block (farmland or IC2 crop stick) uses 1 mB per this many ticks (400 ticks = 20 seconds) |
| `IC2HydrationTarget` | 200 | 0–200 | Water level IC2 crop sticks are kept at while irrigation works (0 turns IC2 watering off) |

## Client

These are set by each player and are not taken from the server.

| Option | Default | Range | What it does |
|---|---|---|---|
| `ZoneHighlightOpacity` | 0.16 | 0.05–0.6 | Opacity of the area highlight (zone button in the GUI) |
| `ZoneHighlightAnimated` | true | | Slowly move the stripes of the area highlight |
