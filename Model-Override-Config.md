The model overrides config can be used to manually override models for certain blocks.
This is especially useful for blocks that change their appearance based on NBT.

Format:  
`[block-to-override]->[override-itemstack]`  
`modid:block;meta{NBT}->modid:item;meta{nbt}`

Both meta and NBT are optional.

Basic Examples:  
`minecraft:furnace->minecraft:dirt`  
`minecraft:furnace->minecraft:dirt;1`  
`minecraft:log;1->minecraft:stone;2`  

Advanced Examples:  
`energymod:generator{energy:300}->energymod:battery;1`  
`buildingmod:bricks;1{type="red"}->buildingmod:brick{type="orange"}`




