I'm too lazy to actually document config here, so...

Here is the [Config class](https://github.com/Luke100000/ImmersiveAircraft/blob/1.20.1/common/src/main/java/immersive_aircraft/config/Config.java).

And here are some [additional descriptions](https://github.com/Luke100000/ImmersiveAircraft/blob/1.20.1/common/src/main/resources/assets/immersive_aircraft/lang/en_us.json#L90).

## Custom ammunition
Add ammunition to `gunpowderAmmunition`, provided as cents of a full unit. Faster shooting weapons such as the rotary cannon will then use e.g., 10 cents per shot.

Since roughly 20 million people asked, the bomb bay also supports custom entities by mapping the item to an entity ID via `bombBayEntity`.
Remember to also define the ammunition value in `bombBayAmmunition`, and if something breaks, you won't receive support :)

## Old style repair / Vanilla Boat repair

Set `regenerateHealthEveryNTicks` to e.g., 10 to let the aircraft repair 10% every second.

Set `requireShiftForRepair` to true to allow entering broken aircraft.