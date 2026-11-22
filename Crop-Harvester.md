The **Crop Harvester** is a Thermal Expansion–style machine. It harvests ripe crops around itself, replants them,
speeds up their growth with fertilizer and, with the Irrigation Module, keeps the farmland wet.

![Harvesting in progress](https://raw.githubusercontent.com/DLAnton/ThermalHarvester/main/docs/images/harvesting.jpg)

## Recipe

```
 X       X  Iron Hoe
YCY      Y  Hopper
IPI      C  Machine Frame
         I  Copper Gear
         P  Reception Coil
```

## Working area

* The machine works in a **square centered on itself**. It checks it column by column.
* Every column is **three blocks tall**: plants one block below the machine, level with it and one block above it.
  A regular field next to the machine is the middle layer.

![Three working layers](https://raw.githubusercontent.com/DLAnton/ThermalHarvester/main/docs/images/three_layers.png)

* The zone button in the GUI cycles the area highlight in the world:
  off → processed farmland → whole working area.

## What it harvests

* Ripe crops growing **on farmland**, from any mod. Unripe crops are left alone.
* After harvesting, the crop is **replanted right away** with a seed from its own drops. If a plant can't be
  replanted this way, it is not harvested, so the machine never leaves empty farmland behind.
* **Pumpkins and melons** are picked from stems growing on farmland. The stem stays.
* **IC2 crop sticks**: harvesting, weeding, nutrients and watering (see [[Compatibility]]).
* **Nether wart on soul sand**: off by default, turned on with `NetherWartOnSoulSand` in the [[Configuration]].
* Harvesting is done by a fake player that fires a block-break event, so claim and protection mods are respected.

## Levels

Upgrade the machine with Thermal Expansion upgrade kits, like any TE machine.

| Level | Area | Augment slots | Columns per second | Full sweep |
|---|---|---|---|---|
| Basic | 3×3 | 0 | 1 | 9 s |
| Hardened | 5×5 | 1 | 2 | 12.5 s |
| Reinforced | 7×7 | 2 | 4 | 12 s |
| Signalum | 9×9 | 3 | 8 | 10 s |
| Resonant | 11×11 | 4 | 16 | 7.5 s |

Energy storage and input rate grow with the level the same way as on other TE machines.

## Energy and sleep mode

* **5 RF** per checked column and **200 RF** per harvested crop or removed weed.
  Every Harvest Area Extender adds **+25%** to both.
* When there is nothing to do, the machine **sleeps**: red lamps, 0 RF/t. Every 5 seconds it checks the area for
  free and wakes up when something appears.
* When the output storage is full, harvesting waits and nothing is dropped on the ground. Unripe plants keep getting
  fertilized while there is fertilizer, then the scan stops. Once there is room again, work resumes within 5 seconds.

## Front panel

The front of the machine shows what it is doing.

![Front panel states](https://raw.githubusercontent.com/DLAnton/ThermalHarvester/main/docs/images/panel_states.png)

| Element | Meaning |
|---|---|
| Lamps | dark: no power or no redstone signal; red: nothing to do; running green: working (scanning or watering) |
| Window | animated while harvesting; pulsing orange frame: output storage is full |
| Slot | dark: no fertilizer; steady amber: fertilizer in storage; running teeth: fertilizer is being used |

## Fertilizer

Put fertilizer into the left slot. It is turned into an internal storage of up to **1000 growth cycles**, which is
spent only on crops that are still growing.

![GUI: fertilizer tooltip and area highlight](https://raw.githubusercontent.com/DLAnton/ThermalHarvester/main/docs/images/gui_tooltip.png)

| Fertilizer | Growth speed | Cycles per item |
|---|---|---|
| Bone Meal, Phyto-Gro, IC2 Fertilizer, Forestry Fertilizer | ×2 | 64 |
| Forestry Compost | ×2 | 32 |
| Rich Phyto-Gro | ×3 | 128 |
| Fluxed Phyto-Gro | ×4 | 192 |

* Fertilizers of different strength **blend** in storage. The strength becomes the average over growth cycles:
  100 cycles of ×2 + 100 cycles of ×4 = 200 cycles of ×3.
* The next item from the slot is taken only when it fits into the storage. The tooltip tells what comes next.
* The list and the numbers can be changed in the [[Configuration]]. JEI/HEI shows a "Harvester Fertilizers" page.
* Dismantling the machine with a wrench keeps the fertilizer storage and energy in the item.

## Augments

![Four augments](https://raw.githubusercontent.com/DLAnton/ThermalHarvester/main/docs/images/augments.png)

| Augment | Effect | Limit |
|---|---|---|
| Harvest Area Extender | +1 block on every side; stacks (Resonant + 4 = 19×19); +25% energy each | as many as slots |
| Irrigation Module | 10,000 mB water tank. While it has water and power, all farmland in the area stays wet, like next to water. Uses 1 mB per farmland block every 20 s (11×11 ≈ 6 mB/s, a full tank lasts about 27 minutes). Also waters IC2 crop sticks | one per machine |
| Fertilizer Recycler | 20% chance not to spend fertilizer; stacks up to 80% | as many as slots |
| Growth Catalyst | +1 to fertilizer strength (×2 → ×3); fertilizer is spent faster | one per machine |

### Augment recipes

| Augment | Pattern | Ingredients |
|---|---|---|
| Harvest Area Extender | ` G ` / `RCR` / ` G ` | C Redstone Servo, R Redstone, G Bronze Ingot |
| Irrigation Module | ` T ` / `SCS` / ` T ` | C Reservoir (basic), S Redstone Servo, T Tin Ingot |
| Fertilizer Recycler | ` G ` / `ICI` / ` X ` | C Redstone Servo, G Silver Gear, I Rich Phyto-Gro, X Hopper |
| Growth Catalyst | ` G ` / `ICI` / ` X ` | C Electrum Coil, G Lumium Gear, I Fluxed Phyto-Gro, X Hardened Glass |

## Sides

Like other TE machines:

| Color | Meaning |
|---|---|
| Blue | input: fertilizer, and water with the Irrigation Module |
| Green | fertilizer only |
| Purple | water only (with the Irrigation Module) |
| Orange | harvest output |

Auto-input and auto-output become available from the same machine level as on other TE machines.
Owner protection, redstone control and the other TE tabs work as usual.
