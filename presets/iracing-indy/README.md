<!-- Made by scripts/Build-Readmes.ps1 from info.json and iracing-indy.dashpro: change those, not this file -->
[← All presets](../../README.md)

# iRacing Indy

A basic iRacing IndyCar dash for the Dallara iR18, with everything you can change in the car on oval and road races. Primary has the tires, weight jacker, front and rear roll bars, brake bias, boost, regen, fuel mix, push-to-pass, throttle shape, incidents and fuel, with a rev bar on top and throttle and brake sidebars. Quali has the delta, estimated lap and average tire temperatures next to the weight jacker, roll bars and brake bias, and there are full-screen Standings, Damage and Map pages.

![Primary](pages/01-primary.png)

| | |
| --- | --- |
| **Author** | Edward Peltz |
| **Tags** | `iRacing` `IndyCar` `Dallara iR18` `Open Wheel` `Oval` `Road` `Standard` |
| **Pages** | 5: Primary, Leaderboard, Damage, Map, Quali |
| **Added** | 2027-01-02 |
| **Updated** | 2027-01-02 |
| **Preset format** | v1 |

## Import
In the Lovely Plugin, open **Dash Pro**, click **Browse Presets**, pick **iRacing Indy** and click **Import**.

Or download [iracing-indy.dashpro](iracing-indy.dashpro), then click **Import** at the top right of the Dash Pro page and choose the file.

Importing replaces the pages and layouts, the Lap Review and the Alerts & Notifications settings of the level you have selected: All Devices, a device, a sim, a class or a vehicle.

## Pages

### 1. Primary
![Primary](pages/01-primary.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Race |
| **Topbar** | Rev Bar |
| **Sidebars** | Throttle (left), Brake (right) |
| **Left modules** | 2 x 2: Tire Front Left, Tire Front Right / Tire Rear Left, Tire Rear Right |
| **Right modules** | 3 x 3: Weight Jacker, Front Roll Bar, Rear Roll Bar / Incidents, Brake Bias / Boost, Regen, Fuel Mix |
| **Central column** | Speed, Time Remaining, Current Lap, Weather · sector bar |
| **Bottom left** | Fuel, Refuel |
| **Bottom right** | Fuel Average, Fuel Time Left, Fuel Laps Left |
| **Data row** | Position, Session Best, P2P, Throttle Shape |

### 2. Leaderboard
![Leaderboard](pages/02-leaderboard.png)

| | |
| --- | --- |
| **Layout** | Full Screen: Standings |
| **Sessions** | Practice, Race |
| **Topbar** | Utility Bar |

### 3. Damage
![Damage](pages/03-damage.png)

| | |
| --- | --- |
| **Layout** | Full Screen: Damage |
| **Sessions** | Practice, Race |
| **Topbar** | Utility Bar |

### 4. Map
![Map](pages/04-map.png)

| | |
| --- | --- |
| **Layout** | Full Screen: Map Static |
| **Sessions** | Practice, Race |
| **Topbar** | Linear Map |

### 5. Quali
![Quali](pages/05-quali.png)

| | |
| --- | --- |
| **Layout** | Modular |
| **Sessions** | Practice, Qualifying |
| **Topbar** | Delta |
| **Sidebars** | Fuel (left), Linear Map (right) |
| **Left modules** | 3 x 3: Delta / Tire Front Left AVG / Tire Rear Left AVG |
| **Right modules** | 3 x 3: Estimated Lap / Tire Front Right AVG, Weight Jacker, Brake Bias / Tire Rear Right AVG, Front Roll Bar, Rear Roll Bar |
| **Central column** | Speed, Time Remaining, Functions, Weather · sector bar |
| **Bottom right** | Fuel Time Left, Fuel Laps Left |
| **Data row** | Lap, Position, Last Lap, Class Session Best |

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
