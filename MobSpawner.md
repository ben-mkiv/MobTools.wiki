# MobSpawner
* can replicate/spawn mobs from a [MobCartridge](MobCartridge)
* uses Forge Energy by default (can be disabled in the config)
* default spawn cost is `10FE * mob health` (can be configured)
* encourages player to good placement by color indicator (mobs only spawn within the chunk the spawner was placed in, when placed close to chunkBorder the spawn radius is decreased by default (can be disabled in config))
* can spawn boss mobs when enabled in config (disabled by default)
* mob cap limit (can be configured, defaults to 10 mobs in spawn area)
* can be disabled with redstone signal
* radius can be controlled within gui


---
## Placement
when holding a MobSpawner, and facing any block in the world, the color of the middle indicates the quality of the current position (press `F3 + g` to enable/disable the chunk grid)

* green: mob spawner can make use of maximal radius, and its 1 block space between spawnarea and chunkborder to place a wall around the spawn area
* orange: mob spawner can make use of maximal radius, but mobs could travel to neighboring chunks
* red: mob spawner radius will be decreased when placed, and mobs could travel to neighboring chunks

---
## Recipes
### MobSpawner

![MobSpawner](https://i.imgur.com/RwcnK4y.png)
* 6x Iron Bars
* 1x Block of Iron
* 1x Block of Redstone
* 1x Netherite Ingot

---
## Upgrades

### Speed Upgrade
allows to set a lower tick delay between spawn waves


![](https://i.imgur.com/HGNNlbj.png)
* 4x Iron Ingot
* 4x Iron Bars
* 1x Block of Redstone

### Range Upgrade
allows to set a larger spawn radius 


![](https://i.imgur.com/kWVw6Um.png)
* 4x String
* 4x Iron Bars
* 1x Ender Pearl