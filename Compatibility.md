## Required and optional mods

| Mod | | What it adds |
|---|---|---|
| Minecraft Forge 1.12.2 | required | |
| CoFH Core, Thermal Foundation, Thermal Expansion | required | the machine is built on Thermal Expansion |
| CodeChickenLib | required | on Cleanroom, CodeChicken Lib CRE works too |
| IndustrialCraft 2 | optional | crop stick support, IC2 fertilizer |
| Forestry | optional | Forestry fertilizer and compost |
| JEI or HEI | optional | "Harvester Fertilizers" page |
| Hwyla | optional | tooltip with storage, fertilizer and water |

### Tested versions

Forge 14.23.5.2864, CoFH Core 4.6.6, Thermal Foundation 2.6.7, Thermal Expansion 5.5.7, CodeChicken Lib CRE 3.3.8,
IndustrialCraft 2 2.8.222-ex112, Forestry 5.8.2, HEI 4.36.1, Hwyla 1.8.26.

The mod also runs on **Cleanroom**.

## Crops from other mods

The machine does not need a list of supported mods. It works with a plant when:

* it grows **on farmland** (vanilla farmland or a block based on it);
* it has a normal growth stage, so the machine can tell when it is ripe;
* one of its drops can plant it again.

Plants that don't grow on farmland, like sugar cane, cactus, cocoa or saplings, are left alone. Pumpkins and melons are picked
from stems on farmland, and the stem stays. Nether wart on soul sand can be turned on in the [[Configuration]].

To keep the machine away from a certain plant, add it to `Blacklist` in the [[Configuration]].

## IndustrialCraft 2

![IC2 crop sticks with rubber reed](https://raw.githubusercontent.com/DLAnton/ThermalHarvester/main/docs/images/ic2_crop_sticks.jpg)

With IC2 installed the machine also tends **crop sticks** in its area, similar to IC2's own Crop Harvester and
Crop-Matron:

* harvests ripe IC2 crops;
* removes weeds (`RemoveIC2Weeds`);
* refills nutrients from the fertilizer storage (`IC2Nutrients`, `IC2NutrientCostPer10`);
* with the Irrigation Module, keeps the crop sticks' water level up (`IC2HydrationTarget`);
* accepts IC2 Fertilizer in the fertilizer slot.

## Forestry

Forestry Fertilizer and Forestry Compost are accepted as fertilizer. See the table on the [[Crop Harvester]] page.

## JEI / HEI

The "Harvester Fertilizers" page lists every accepted fertilizer with its growth speed, the speed with the Growth
Catalyst and the number of cycles per item. On a server it shows the server's values, and a fertilizer that the server does not accept is marked
"Not used on this server".

## Hwyla

Looking at the machine shows what is in its output storage (same items are grouped), the fertilizer storage and
the water in the tank.

## Claim and protection mods

Harvesting is done by a fake player and fires a normal block-break event. Mods that protect land (claims,
spawn protection and so on) can stop the machine the same way they would stop a player.
