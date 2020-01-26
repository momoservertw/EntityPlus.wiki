**Index:**  
* **[Spawn](https://github.com/momoservertw/EntityPlus/wiki/Spawn)**
* **[Spawn Limit](https://github.com/momoservertw/EntityPlus/wiki/Spawn-Limit)**
* **[Purge](https://github.com/momoservertw/EntityPlus/wiki/Purge)**
* **[Damage](https://github.com/momoservertw/EntityPlus/wiki/Damage)**
* **[Damage-Skip-Duration](https://github.com/momoservertw/EntityPlus/wiki/Damage-Skip-Duration)**
* **[Spawner](https://github.com/momoservertw/EntityPlus/wiki/Spawner)**
* **[MythicMobs Drop](https://github.com/momoservertw/EntityPlus/wiki/MythicMobs-Drop)**
***
```
Config-Version: 7
Debugging: false
Check-Updates: true
Custom-Groups: true
```
* **Config-Version** - The configuration version.
* **Debugging** - To print the debug messages in console when an entity spawns.
* **Check-Updates** - Check the plugin version and updates when server started. 
* **Custom-Groups** - Enable the custom groups in groups.yml.

```
General:
  mob-spawn-range: 3
  Nearby-Players-Range: 32
```
* **mob-spawn-range** - The spawn range of monster. Please set the same value from your Spigot.yml. Features: [Spawn-Limit](https://github.com/momoservertw/EntityPlus/wiki/Spawn-Limit), [Purge](https://github.com/momoservertw/EntityPlus/wiki/Purge)
* **Nearby-Players-Range** - The checking player range near a location.  Features: [Spawner](https://github.com/momoservertw/EntityPlus/wiki/Spawner)
***