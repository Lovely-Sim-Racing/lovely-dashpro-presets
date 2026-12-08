<!-- Made by scripts/Build-Readmes.ps1 from info.json and minimal.dashpro: change those, not this file -->
[← All presets](../../README.md)

# Minimal

A clean, easy-to-read dash for every sim and every screen size: only the essentials, in large single modules. Race has the tires, position, last lap, fuel laps and the gaps ahead and behind; Quali has the estimated, last, best and optimal laps with the sector bar; Relative is full screen. On the XL, MXL and UXL the extra columns add best laps, fuel and driver aids without repeating anything on the page.

![Race](pages/01-race.png)

| | |
| --- | --- |
| **Author** | Lovely Sim Racing |
| **Tags** | `Official` `Lovely Sim Racing` `Minimal` `All Sims` `Standard` `XL` `MXL` `UXL` |
| **Pages** | 3: Race, Quali, Relative |
| **Added** | 2026-12-09 |
| **Updated** | 2026-12-09 |
| **Preset format** | v1 |

## Import
In the Lovely Plugin, open **Dash Pro**, click **Browse Presets**, pick **Minimal** and click **Import**.

Or download [minimal.dashpro](minimal.dashpro), then click **Import** at the top right of the Dash Pro page and choose the file.

Importing replaces the pages and layouts, the Lap Review and the Alerts & Notifications settings of the level you have selected: All Devices, a device, a sim, a class or a vehicle.

## Pages

### 1. Race
![Race](pages/01-race.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Race |
| **Topbar** | Delta |
| **Left modules** | 2 x 2: Tire Front Left, Tire Front Right / Tire Rear Left, Tire Rear Right |
| **Right modules** | 3 x 3: Position / Last Lap / Fuel Laps Left |
| **Central column** | Speed |
| **Bottom left** | Track Ahead |
| **Bottom right** | Track Behind |
| **Data row** | Lap, Time Remaining |

### 2. Quali
![Quali](pages/02-quali.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Qualifying |
| **Topbar** | Delta |
| **Left modules** | 3 x 3: Estimated Lap / Last Lap / Session Best |
| **Right modules** | 2 x 2: Tire Front Left, Tire Front Right / Tire Rear Left, Tire Rear Right |
| **Central column** | Speed, Session Time · sector bar |
| **Bottom left** | Optimal Best Lap |
| **Bottom right** | Position |
| **Data row** | Lap, Time Remaining |

### 3. Relative
![Relative](pages/03-relative.png)

| | |
| --- | --- |
| **Layout** | Full Screen: Relative |
| **Sessions** | Practice, Qualifying, Race |

## Lap Review
![Lap Review](lap-review.png)

| | |
| --- | --- |
| **Sessions** | Practice, Qualifying, Race |
| **Practice** | Strip 1-3-1: Lap Time, Sector Deltas, Lap Delta |
| **Qualifying** | Strip 1-3-1: Lap Time, Sector Deltas, Lap Delta |
| **Race** | Strip 1-3-1: Position, Sector Deltas, Lap Time |
| **Shows** | 3.5 s after each lap, normal colours |

## Alerts & Notifications
| Alert | Shown as |
| --- | --- |
| Vehicle Settings | Full Screen, inverted, 1 s |
| Rotary Dials | Full Screen, normal colours |
| Pit Limiter | Small, normal colours |
| Engine & Ignition | Small, normal colours |
| Launch Mode | Off |
| Lift Now | Strip, normal colours |
| Fuel Warnings | Fuel blinks at 4 laps, LOW FUEL at 2 laps, PIT NOW |
| Engine Warnings | Water temperature (110°), oil temperature (130°), oil pressure, fuel pressure |
| Penalty | On |
| Flags | On |
| Damage | Strip, 7.5 s |

---

Screenshots: the 854x480 Lovely Dashboard Pro with sample race data (Le Mans Ultimate at Spa). Shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
