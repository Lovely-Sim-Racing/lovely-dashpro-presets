<!-- Made by scripts/Build-Readmes.ps1 from info.json and michi-hoyer-lmu.dashpro: change those, not this file -->
[← All presets](../../README.md)

# Michi Hoyer LMU

For LMU Hypercars, built around virtual energy, on ten pages. The primary page has the delta, estimated lap, 5 and 10 lap averages, pit loss and pit window, class gaps, the driver aids with brake migration, regen and state of charge, and the VE target and laps left along the bottom. Qualifying adds the sectors and the class cars ahead and behind, Strategy has the pit loss, refuel, VE ratio and pit window, and Car Status the tires and damage, with full-screen Opponents, Leaderboard, Relative, Tyre Info and Damage pages.

![Primary](pages/01-primary.png)

| | |
| --- | --- |
| **Author** | Michi Hoyer |
| **Tags** | `LMU` `Hypercar` `Endurance` `Standard` |
| **Pages** | 10: Primary, Opponents, Qualifying, Leaderboard, Relative, Tyre Info FULL, tyre, Car Status, Damage, Strategy |
| **Added** | 2026-11-30 |
| **Updated** | 2026-11-30 |
| **Preset format** | v1 |

## Import
In the Lovely Plugin, open **Dash Pro**, click **Browse Presets**, pick **Michi Hoyer LMU** and click **Import**.

Or download [michi-hoyer-lmu.dashpro](michi-hoyer-lmu.dashpro), then click **Import** at the top right of the Dash Pro page and choose the file.

Importing replaces the pages and layouts, the Lap Review and the Alerts & Notifications settings of the level you have selected: All Devices, a device, a sim, a class or a vehicle.

## Pages

### 1. Primary
![Primary](pages/01-primary.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Qualifying, Race |
| **Topbar** | Utility Bar |
| **Sidebars** | SoC (left), Linear Map (right) |
| **Left modules** | 3 x 3: Delta / Estimated Lap, 5 Lap Average, 10 Lap Average / Pit Loss, Pit Window, Class Gaps |
| **Right modules** | 3 x 3: TC, TC 2, TC Slip / ABS, Brake Bias, Brake Migration / Regen, SoC, Engine Map |
| **Central column** | Speed, Position, Session Time, Weather · Inputs · sector bar |
| **Bottom left** | Target, VE Laps Left, VE 5 Lap Average |
| **Bottom right** | Refuel, VE Ratio, VE Last Lap |
| **Data row** | Last Lap, Session Best, Time Remaining, Lap |

### 2. Opponents
![Opponents](pages/02-opponents.png)

| | |
| --- | --- |
| **Layout** | Full Screen: Class Opponents |
| **Sessions** | Race |
| **Topbar** | Delta |
| **Sidebars** | SoC (left), Linear Map (right) |

### 3. Qualifying
![Qualifying](pages/03-qualifying.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Qualifying, Race |
| **Topbar** | Delta |
| **Left modules** | Multifunction Modules (the pages set in the plugin) |
| **Right modules** | 3 x 3: Delta / Estimated Lap / Session Best |
| **Central column** | Delta, Time Remaining, Functions, Weather · Inputs · sector bar |
| **Bottom left** | TC, TC 2, TC Slip |
| **Bottom right** | Brake Bias, Brake Migration, VE Laps Left |
| **Data row** | Position, Last Lap, Optimal Best Lap, Class Session Best |

### 4. Leaderboard
![Leaderboard](pages/04-leaderboard.png)

| | |
| --- | --- |
| **Layout** | Full Screen: Standings |
| **Sessions** | Practice, Qualifying, Race |
| **Topbar** | Utility Bar |
| **Sidebars** | SoC (left), Linear Map (right) |

### 5. Relative
![Relative](pages/05-relative.png)

| | |
| --- | --- |
| **Layout** | Full Screen: Relative |
| **Sessions** | Practice, Qualifying, Race |
| **Topbar** | Utility Bar |
| **Sidebars** | SoC (left), Linear Map (right) |

### 6. Tyre Info FULL
![Tyre Info FULL](pages/06-tyre-info-full.png)

| | |
| --- | --- |
| **Layout** | Full Screen: Tire Info |
| **Sessions** | Practice, Race |
| **Topbar** | Delta |
| **Sidebars** | Fuel (left), Linear Map (right) |

### 7. tyre
![tyre](pages/07-tyre.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Qualifying, Race |
| **Topbar** | Delta |
| **Sidebars** | Fuel (left), Linear Map (right) |
| **Left modules** | 2 x 2: Tire Front Left, Tire Front Right / Tire Rear Left, Tire Rear Right |
| **Right modules** | Multifunction Modules, pinned to Tire & Wheel AVG |
| **Central column** | Speed, Time Remaining, Functions, Weather · Inputs · sector bar |
| **Bottom left** | Fuel, Refuel |
| **Bottom right** | VE %, VE Average, VE Time Left |
| **Data row** | Position, Optimal Best Lap, Estimated Lap, Class Session Best |

### 8. Car Status
![Car Status](pages/08-car-status.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Race |
| **Topbar** | Delta |
| **Sidebars** | SoC (left), Fuel / VE (right) |
| **Left modules** | Multifunction Modules, pinned to Tire & Wheel |
| **Right modules** | Multifunction Modules, pinned to Damage |
| **Central column** | Speed, Time Remaining, Functions, Weather · sector bar |
| **Bottom left** | VE Ratio, Refuel |
| **Bottom right** | VE %, VE 5 Lap Average, VE Laps Left |
| **Data row** | Position, Optimal Best Lap, Estimated Lap, Class Session Best |

### 9. Damage
![Damage](pages/09-damage.png)

| | |
| --- | --- |
| **Layout** | Full Screen: Damage |
| **Sessions** | Practice, Race |
| **Topbar** | Utility Bar |

### 10. Strategy
![Strategy](pages/10-strategy.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Qualifying, Race |
| **Topbar** | Utility Bar |
| **Sidebars** | Fuel (left), Linear Map (right) |
| **Left modules** | Multifunction Modules, pinned to Pit Loss |
| **Right modules** | 3 x 3: Refuel, VE Ratio / Target / VE 5 Lap Average |
| **Central column** | Time Remaining, 5 Lap Average, 10 Lap Average, Weather · sector bar |
| **Bottom left** | Position, Estimated Lap |
| **Bottom right** | Pit Window |
| **Data row** | Class Ahead, Class Behind, VE %, VE Laps Left |

## Lap Review
![Lap Review](lap-review.png)

| | |
| --- | --- |
| **Sessions** | Practice, Qualifying |
| **Layout** | Strip 1-3-1: Position, Sectors, Lap Delta |
| **Shows** | 3.5 s after each lap, normal colours |

## Alerts & Notifications
| Alert | Shown as |
| --- | --- |
| Vehicle Settings | Strip, normal colours, 1 s |
| Rotary Dials | Full Screen, normal colours |
| Pit Limiter | Small, normal colours |
| Engine & Ignition | Small, normal colours |
| Launch Mode | Off |
| Lift Now | Strip, normal colours |
| Fuel Warnings | Fuel blinks at 4 laps, LOW FUEL at 2 laps, PIT NOW |
| Engine Warnings | Water temperature (110°), oil temperature (130°), oil pressure, fuel pressure |
| Penalty | On |
| Flags | On |
| Damage | Block, 7.5 s |

---

Screenshots: the 854x480 Lovely Dashboard Pro with sample race data (Le Mans Ultimate at Spa). Shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
