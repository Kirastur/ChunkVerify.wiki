The heart of the ChunkVerify plugin is the bulk loading and unloading of chunks.

## PaperMC
PaperMC offers an async chunk load. So for the chunk load we trigger the chunk loading and getting a future for it.

    if (PaperLib.isPaper()) {
        chunkLoadFuture = PaperLib.getChunkAtAsync(chunkInfoWorld.getWorld(), getChunkX(), getChunkZ(), true);
    }

Then on every tick we come back and check if the futute is still pending. When te future is finished, we try the next chunk. 

## Spigot
The regular way to forceload a chunk is to generate a chunk ticket

    chunkInfoWorld.getWorld().addPluginChunkTicket(getChunkX(), getChunkZ(), chunkInfoWorld.getPlugin());

But spigot dosn't inform us when the chunk is loaded. After the chunk ticket is created, all queries if the chunk is loaded returns true, regardless of the real state of the chunk. So we need to guess the speed spigot is loading the chunks. To control this, we use the configuratin pameter "analyzeSpeed". This parameter defines the number of idle ticks between each chunk ticket generation.

We cannot give you an "optimal" speed. if you set the speed to "1", we have 20 ticks (1 second) between each chunk load (see [[Configuration]]). This is safe, but too slow for practical usage. If you set the speed to the maximum value of "5" (one chunk load every tick), this may be too fast if many chunks must be re-generated or repaired by the Minecraft server. So you must find your optimal speed on yourself. 

