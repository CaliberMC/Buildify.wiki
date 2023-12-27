# Block Picker Mod Compat

Buildify uses Minecraft's BlockFamilies to easily create the Block Picker lists for each block type.  For an example of how to implement your own BlockFamilies, check out the [Caliber-Mod](https://github.com/CaliberMC/Caliber-Mod/tree/master/src/main/java/com/calibermc/caliber/data) repository to see how we did it there.  This is going to be the easier option for Mods with a large number of blocks that need to be added.   

To integrate Block Picker into your mod follow these easy steps!
1. Add the following line to your repositories section in your build.gradle file:
```
repositories {
    maven {
        name = "Repsy"
        url = "https://repo.repsy.io/mvn/chappie"
    }
}
```
2. Add the following line to your dependencies section in your build.gradle file: 
```    
dependencies {
    implementation fg.deobf("calibermc:buildify:0.1.0-1.18.2b")
}
``` 
3. Create a class for working with the Buildify API.
```
package com.calibermc.caliber.util.compat;

import com.calibermc.buildify.util.BlockPickerStatesJson;
import com.calibermc.caliber.data.ModBlockFamilies;
import com.calibermc.caliber.data.ModBlockFamily;

import java.util.ArrayList;

public class BuildifyBlockPicker {

    public static void init() {
        for (ModBlockFamily modBlockFamily : ModBlockFamilies.getAllFamilies().toList()) {
            BlockPickerStatesJson.registerBlockFamily(modBlockFamily.getBaseBlock(), () ->
                    new ArrayList<>(modBlockFamily.getVariants().entrySet().stream()
                            .filter(p -> !p.getKey().equals(ModBlockFamily.Variant.WALL_SIGN))
                            .map(p -> p.getValue().asItem().getDefaultInstance()).toList()));
        }
    }
}
```