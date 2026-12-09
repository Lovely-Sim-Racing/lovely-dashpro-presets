<!-- Made by scripts/Build-Readmes.ps1 from info.json and iracing-mm-racing-gt.dashpro: change those, not this file -->
[← All presets](../../README.md)

# iRacing MM Racing GT

A lite iRacing dashboard for GT racing, with a race page and a qualifying page. Primary has the tire status, TC, TC 2, ABS and brake bias, the pit loss and the water and oil temperatures, incidents, the iRating estimate, and the fuel along the bottom; Quali has the delta, the estimated, last and best laps, the standings and the driver aids. Flag sidebars on Primary, delta sidebars on Quali, and the Utility Bar on top. Set the left MFM page you want for the race (Track or Class Opponents, Pit Loss...).

![Primary](pages/01-primary.png)

| | |
| --- | --- |
| **Author** | Matej Mejak |
| **Tags** | `iRacing` `GT3` `Standard` |
| **Pages** | 2: Primary, Quali |
| **Added** | 2026-12-09 |
| **Updated** | 2026-12-09 |
| **Preset format** | v1 |

## Import
In the Lovely Plugin, open **Dash Pro**, click **Browse Presets**, pick **iRacing MM Racing GT** and click **Import**.

Or download [iracing-mm-racing-gt.dashpro](iracing-mm-racing-gt.dashpro), then click **Import** at the top right of the Dash Pro page and choose the file.

Importing replaces the pages and layouts, the Lap Review and the Alerts & Notifications settings of the level you have selected: All Devices, a device, a sim, a class or a vehicle.

## Pages

### 1. Primary
![Primary](pages/01-primary.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Qualifying, Race |
| **Topbar** | Utility Bar |
| **Sidebars** | Flag (left), Flag (right) |
| **Left modules** | Multifunction Modules (the pages set in the plugin) |
| **Right modules** | 3 x 3: TC, TC 2, ABS / Brake Bias / Pit Loss, Water Temp, Oil Temp |
| **Central column** | Speed, Incidents, iRating Estimate · sector bar |
| **Bottom left** | Fuel, Refuel |
| **Bottom right** | Fuel Average, Fuel Time Left, Fuel Laps Left |
| **Data row** | Last Lap, Estimated Lap, Session Best, Class Session Best |

### 2. Quali
![Quali](pages/02-quali.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Qualifying, Race |
| **Topbar** | Utility Bar |
| **Sidebars** | Delta (left), Delta (right) |
| **Left modules** | 3 x 3: Delta / Estimated Lap / Last Lap, Session Best |
| **Right modules** | Multifunction Modules, pinned to Standings |
| **Central column** | Speed, Incidents, Time Remaining · sector bar |
| **Bottom left** | TC, Brake Bias, ABS |
| **Bottom right** | Fuel Time Left, Fuel, Fuel Laps Left |

## Lap Review
![Lap Review](lap-review.png)

| | |
| --- | --- |
| **Sessions** | Practice, Qualifying |
| **Layout** | Strip 2-1-1-1: Lap Time, Lap Delta, Position, Fuel Used |
| **Shows** | 3.5 s after each lap, normal colours |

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
| Flags | Off |
| Damage | Block, 7.5 s |

---

Screenshots: the 854x480 Lovely Dashboard Pro with sample race data (Le Mans Ultimate at Spa). Shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
