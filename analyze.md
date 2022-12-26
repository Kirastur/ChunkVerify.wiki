# Overview
The settings here control the analyse engine (see [[Business Logic]]).

# Parameters in the section "analyse"
## scanMethod
    scanMethod: crawl|fill|worldborder
_Default: crawl_

The "scan" builds the list of chunks which must be analyzed in a later phase. Please see [[Scan Methods]] for the description of the different scan methods.

## scanSpeed
    scanSpeed: 1|2|3|4|5
_Default: 5_

The Minecraft main loop is a single threaded process. So a running chunkverify slows down the rest of the minecraft server. To prevent a bad game experience for the player, you can slow down the chunkverify. The "scan" phase reads the world to detect the generated chunks without loading them. This parameter defines how fast this scan will perform, and is only used if the scanMethod is "crawl" or "fill". It's safe to run the scan at max speed in most circumstances.

## analyzeSpeed
     analyzeSpeed: 1|2|3|4|5
_Default: 5_

This is the same as "scanSpeed", but for the "analyze" step. The analyse tries to load the chunk. The "analyse" is the second step in chunk verify. It commands minecraft to load all chunks which are identified as "generated" in the scan step. This parameter defines how fast the analyse will perform, and is only used for "Spigot" servers. PaperMC and derivates have a better chunk load mechanism, so we can adjust the analyse speed dynamically there.









Normally you mine or remove a block with left-click, and place a block with right-click. But for placing and removing eggs it's a better workflow to place eggs with left-click and remove them with right-click. So we suggest to swap button functionallity while in editor mode.
