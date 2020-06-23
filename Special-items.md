# Remote TNT
```yml
- price: 150
  properties:
  - name: "RemoteTnt"
    fuse-ticks: 50
  stack: "TNT;1;§rRemote TNT"
```
`specials.remote-tnt.detonator-itemstack` is an item you will get when place some block with this property. It uses [Simple Inventories stack style (only YAML!)](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-stack) or default [Itemstack Serialization](https://www.spigotmc.org/wiki/itemstack-serialization/)

[Youtube video](https://youtu.be/l57lTdcsct4)

# Throwable TNT
```yml
- price: 200
  properties:
  - name: "ThrowableTnt"
    fuse-ticks: 50
    velocity: 5.0
  stack: "FIREWORK_ROCKET;1;§rThrowable TNT"
```

# Rideable Projectile
```yml
- price: 500
  properties: "RideableProjectile"
  stack: "ENDER_PEARL;1;§rRideable Ender Pearl"