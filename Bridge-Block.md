Welcome to the Bridge Block page!

---
* [Description](https://github.com/TEAMModding/KalStuff/wiki/bridge-block#description)
* [Mechanics](https://github.com/TEAMModding/KalStuff/wiki/bridge-block#mechanics)

---
##Description:
The bridge block is a block added by KalStuff that uses the power of crushed ender to teleport blocks.

<a href="http://imgur.com/MpAdtUw"><img src="http://i.imgur.com/MpAdtUw.png" title="source: imgur.com" /></a>

---
##Mechanics:

The bridge block can be placed facing any direction in a manner similar to Vanilla [pistons](http://minecraft.gamepedia.com/Piston). An [ender pearl](http://minecraft.gamepedia.com/Ender_pearl) colored dot marks which face is the front.

When right clicked with a block, the bridge block will search for the nearest block in front of it that is either air or another bridge block, starting at the blocks adjacent to it. When it finds an air block, it will take the block the player was holding and place it at that location. This search has no length limits or additional costs, which means that, technically speaking, a player can place blocks from thousands of blocks away.

If the bridge block finds another bridge block, however, it will actually "chain" that bridge and activate it with the item the player is holding. This means the line of blocks will be redirected to wherever the second bridge block is facing. This can happen an infinite amount of times, which means that with a little careful planning and bridge placement, the player can effectively build an entire mansion while standing in one spot. Bridge blocks can not get stuck in a loop trying to activate each other, as they will detect that the chain leads back to them and cancel the block placement.

Bridge blocks can place any block or tile entity available, as long as the block's item is not separate from the block itself, i.e. sugar cane, however they will not remember any NBT tags the block had when used on the bridge. Bridge blocks can also place out other bridge blocks, and will actually place them oriented as if the player had placed them themselves. So if a player stands on top of a bridge block and activates it while holding bridge blocks in their had, the bridge block will place out the bridge blocks in the player's hand facing up. This can allow for building structures floating over large drops or other hazardous areas without the player facing any harm, as bridge blocks will also chain to bridges that they placed.

