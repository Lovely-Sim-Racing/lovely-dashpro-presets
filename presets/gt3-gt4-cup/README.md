<!-- Made by scripts/Build-Readmes.ps1 from info.json and gt3-gt4-cup.dashpro: change those, not this file -->
[← All presets](../../README.md)

# GT3 / GT4 / CUP

A versatile iRacing dashboard for road cars, for qualifying, sprint and endurance races. The primary page has the tires, the driver aids, fuel, the class gaps along the top, incidents and the iRating estimate; Quali keeps to the estimated lap, the last lap, the session best and the position, and Fuel has the fuel averages, laps and time left, refuel and pit loss, with full-screen Relative, Standings and Map pages.

![Primary](pages/01-primary.png)

| | |
| --- | --- |
| **Author** | S.Schels |
| **Tags** | `iRacing` `GT3` `GT4` `Cup` `Sprint` `Endurance` `Standard` |
| **Pages** | 6: Primary, Quali, Relative, Standings, Map, Fuel |
| **Added** | 2026-12-01 |
| **Updated** | 2026-12-01 |
| **Preset format** | v1 |

## Import
In the Lovely Plugin, open **Dash Pro**, click **Browse Presets**, pick **GT3 / GT4 / CUP** and click **Import**.

Or download [gt3-gt4-cup.dashpro](gt3-gt4-cup.dashpro), then click **Import** at the top right of the Dash Pro page and choose the file.

Importing replaces the pages and layouts, the Lap Review and the Alerts & Notifications settings of the level you have selected: All Devices, a device, a sim, a class or a vehicle.

## Pages

### 1. Primary
![Primary](pages/01-primary.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Race |
| **Topbar** | Class Gaps |
| **Sidebars** | Linear Map (left), Delta (right) |
| **Left modules** | Multifunction Modules (the pages set in the plugin) |
| **Right modules** | Multifunction Modules (the pages set in the plugin) |
| **Central column** | Time Remaining, Pit Loss, Weather · sector bar |
| **Bottom left** | Brake Bias, ABS, TC |
| **Bottom right** | Fuel, Fuel Average, Fuel Laps Left |
| **Data row** | Incidents, iRating Estimate, Position, Refuel |

### 2. Quali
![Quali](pages/02-quali.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Qualifying |
| **Topbar** | Delta |
| **Left modules** | 2 x 2: Estimated Lap |
| **Right modules** | 2 x 2: Last Lap / Session Best |
| **Central column** | Time Remaining, Position · sector bar |

### 3. Relative
![Relative](pages/03-relative.png)

| | |
| --- | --- |
| **Layout** | Full Screen: Relative |
| **Sessions** | Practice, Race |
| **Topbar** | Class Gaps |
| **Sidebars** | Linear Map (left), Delta (right) |

### 4. Standings
![Standings](pages/04-standings.png)

| | |
| --- | --- |
| **Layout** | Full Screen: Standings |
| **Sessions** | Practice, Qualifying, Race |
| **Topbar** | Class Gaps |
| **Sidebars** | Linear Map (left), Delta (right) |

### 5. Map
![Map](pages/05-map.png)

| | |
| --- | --- |
| **Layout** | Full Screen: Map Static |
| **Sessions** | Practice, Race |
| **Topbar** | Class Gaps |
| **Sidebars** | Linear Map (left), Delta (right) |

### 6. Fuel
![Fuel](pages/06-fuel.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Race |
| **Left modules** | 2 x 2: Pit Loss |
| **Right modules** | 2 x 2: Fuel 5 Lap Average |
| **Central column** | Time Remaining, 10 Lap Average · sector bar |
| **Bottom left** | Fuel |
| **Bottom right** | Refuel |
| **Data row** | Fuel Laps Left, Fuel Time Left |

## Lap Review
![Lap Review](lap-review.png)

| | |
| --- | --- |
| **Sessions** | Practice, Qualifying, Race |
| **Practice** | Full Screen: Sectors band / Position, Fuel Used, Top Speed |
| **Qualifying** | Full Screen: Lap Delta, Gaps, Tire Wear / Position, Fuel Used, Top Speed |
| **Race** | Full Screen: Lap Delta, Gaps, Tire Wear / Position, Fuel Used, Top Speed |
| **Shows** | 10 s after each lap, normal colours |

## Alerts & Notifications
| Alert | Shown as |
| --- | --- |
| Vehicle Settings | Strip, normal colours, 1 s |
| Rotary Dials | Full Screen, normal colours |
| Pit Limiter | Small, normal colours |
| Engine & Ignition | Small, normal colours |
| Launch Mode | Off |
| Lift Now | Off |
| Fuel Warnings | Fuel blinks at 4 laps, LOW FUEL at 2 laps, PIT NOW |
| Engine Warnings | Water temperature (110°), oil temperature (130°), oil pressure, fuel pressure |
| Penalty | On |
| Flags | On |
| Damage | Block, 7.5 s |

---

Screenshots: the 854x480 Lovely Dashboard Pro with sample race data (Le Mans Ultimate at Spa). Shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
