The Blacklist Config section can be used to blacklist or whitelist certain blocks, entities
or even all blocks or entities from a mod, or all blocks or entities with a certain keyword.  
These blocks then cannot be picked up by the player anymore, whether they are in  
Survival or Creative mode. This config is **NOT** meta-sensitive! (no minecraft:stone;2...)

**Format:**  
`modid:blockname`  
or  
`modid:entityname`

**Examples:**  
**Blocks:**   
`minecraft:lit_furnace`  
This black/whitelists Minecraft's Lit Furnace

`actuallyadditions:*`  
This blacklists every Block from Actually Additions

`creative*`  
This black/whitelists every Block containing the keyword "creative"


**Entities:**  
`minecraft:zombie`  
This black/whitelists the Zombie  

`minecraft:*`  
This black/whitelists every mob from Minecraft  

`minecart*`  
This black/whitelists every entity with the keyword "minecart"  

**Tags:**  
You can black/whitelist tags by prepending a `#` in front of the tag name, like:  
`#c:relocation_not_supported`  
`#neoforge:immovable`



