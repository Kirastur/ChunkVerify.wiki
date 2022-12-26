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

The Minecraft main loop is a single threaded process. So a running chunkverify slows down the rest of the minecraft server. To prevent a bad game experience for the players, you can slow down the chunkverify. The "scan" phase reads the world to detect the generated chunks without loading them. This parameter defines how fast this scan will perform, and is only used if the scanMethod is "crawl" or "fill". It's safe to run the scan at maximum speed in most circumstances.
* 1: Executes one batch each 20 ticks
* 2: Executes one batch each 10 ticks
* 3: Executes one batch each 5 ticks
* 4: Executes one batch each 2 ticks
* 5: Executes one batch each  tick

One tick is 1/20 second.

## analyzeSpeed
     analyzeSpeed: 1|2|3|4|5
_Default: 5_

This is the same as "scanSpeed", but for the "analyze" step. The analyse tries to load the chunk. The "analyse" is the second step in chunk verify. It commands minecraft to load all chunks which are identified as "generated" in the scan step. This parameter defines how fast the analyse will perform, and is only used for "Spigot" servers. "PaperMC" and derivates have a better chunk load mechanism, so we can adjust the analyse speed dynamically there.

The default values for analyzeSpeed is failsave. You can increase the speed if you have a fast CPU. But if you load the chunks faster than the minecraft server can unload them, you will run into an "out of memory" exception. THIS CAN STOP YOUR MINECRAFT SERVER. So be carefull while tuning the speed options here.

## scanBatchSize
    scanBatchSize: Integer
_Default: 10_

The number of chunks which are scanned in one "scan" step. You can increase the number if you have a fast CPU. This does not affect the "analyze" step. While analyzing only one chunk is loaded per step.

## lowHeapWaterMark
    lowHeapWaterMark: Integer
_Default: 100_

To minimize the risk of a java "out of memory" exception, we only try to load chunks if there is ennough memory free. Below the given watermark the scan and analyse pauses. The value is given im MB .

## fixedFrameSize
    fixedFrameSize: Integer
_Default: 0_

If you load a chunk, the neighbour chunks are autmatically loaded as well. To avoid the generation of new chunks if you reach a border chunk, we must let a frame with only "indirect" tested chunks around the world. This frame is viewDistance+2, but you can set this to a fixed value if this dosn't fit. Comment this out or set this to "0" to use the automatic. 

## logInterval
    logInterval: Integer
_Default: 1_

Set the interval for printing intermediate status messages to the server console. The value is given in seconds. Set this to "0" to disable log output
