## Start a chunkverify job for world "world" (simple method)
    ChunkVerifyAPI chunkVerifyAPI = ChunkVerifyProvider.getAPI();
    chunkVerifyAPI.verifyWorld(Bukkit.getWorld("world"));

## Start a chunkverify job for world "world" (extended method)
    ChunkVerifyAPI chunkVerifyAPI = ChunkVerifyProvider.getAPI();
    ChunkInfoWorld chunkInfoWorld = chunkVerifyAPI.createChunkInfoWorld(Bukkit.getWorld("world"));
    chunkVerifyAPI.addJobToQueue(chunkInfoWorld);

## Broadcast a message when job has finished
    @EventHandler
    public void onChunkVerifyFinishedEvent(ChunkVerifyFinishedEvent event) {
        ChunkInfoWorld chunkInfoWorld = event.getChunkInfoWorld();
        ChunkVerifyAPI chunkVerifyAPI = ChunkVerifyProvider.getAPI();
        String message = chunkVerifyAPI.logFinishInfo(chunkInfoWorld);
        Bukkit.broadcastMessage(message);
    }
        

