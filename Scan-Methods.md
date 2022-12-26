The first step in verifying the chunks is to create a list of chunks which should be verified. Depending on the world configuration you must selecting an aproriate scan mechanism.

## Crawl
The scan starts at the spawnpoint and iteratively asks all neighbours if they are generated. Only generated chunks will be added to the list. This is the default method. Crawling will not work if you have a world migrated from a previous Minecraft version. Depending on the world verison Minecraft marks chunks as not-generated even if they were generated with a previous Mincecraft version and need an update (e.g. to add the caves in MC 1.18). 

## Fill
Especially on papermc when you migrate your map from a previous version, the "generated" test delivers a false negative. As a result only the area around the spawnpoint is analyzed. In this situation do the following: Login into the game with your character, teleport to the spawnpoint and from there travel along the border of your world. This travel triggers papermc to set the visited chunks as generated. If your journey builds a closed polygon of generated chunks, all chunks inside this polygon will be analyzed also, marking them as generated.

## Worldborder
This is a fallback mechanism if all intelligent checks above are not working. The plugin asks Minecraft for the worldborder and analyses all blocks inside it. Take care that you already have set a worldborder before using this option. This scan method will not work if you didn't set a worldborder before or the worldborder is too large.
