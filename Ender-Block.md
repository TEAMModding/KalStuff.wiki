Welcome to the Ender Block page!

___
* History
* Recipe
* Functions
* Code
* Pictures  

**History:** 
 
Mentioned by CircuitLord to Kalman, the Ender Block has become a important block in the KalStuff mod. CircuitLord came up with the idea after he had just built an enderman farm, and explained that he was "Drowning in ender pearls." Thus, the idea for the Ender Block was created.  

**Recipe:**

![Recipe](http://minecraftrecipedesigner.com/creations/119588.png)

**Function:**  

At the moment, the Ender Block has no use except compacting ender pearls. It is possible this block could be used in the creation of a teleporter.

**Code:**  
>
package com.team.kalstuff.block;
>
import com.team.kalstuff.StartupCommon;
>
import net.minecraft.block.Block;
import net.minecraft.block.material.Material;
>
public class BlockEnder extends Block {
>
	public BlockEnder() {
		super(Material.rock);
		this.setCreativeTab(StartupCommon.kalStuffTab);
		this.setHardness(5.0F);
	}
	
	
>	
}  

**ScreenShots:**