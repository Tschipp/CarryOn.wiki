The model overrides config can be used to manually override models for certain blocks.
This is especially useful for blocks that change their appearance based on NBT.

Format:  
`[block-to-override]->[override]`  
`modid:block;meta{NBT}->(type)modid:item;meta{nbt}`

Meta, NBT and the type are optional.  
The type defaults to "item".  

Basic Examples:  
`minecraft:furnace->minecraft:dirt`  
`minecraft:furnace->minecraft:dirt;1`  
`minecraft:log;1->minecraft:stone;2`   
`minecraft:hopper->(block)minecraft:hopper`   
`minecraft:flower->(item)minecraft:flower`  
 

Advanced Examples:  
`energymod:generator{energy:300}->energymod:battery;1`  
`buildingmod:bricks;1{type="red"}->buildingmod:brick{type="orange"}`




