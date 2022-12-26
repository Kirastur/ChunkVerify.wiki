# Overview
The ChunkInfo Manager is responsible for executing a chunkverify. 

# API functions
### createChunkInfoWorld
    public ChunkInfoWorld createChunkInfoWorld(World world)
Generate a ChunkInfoWorld job for the given world. This object can later be used to perform a chunkverify.

### performVerify
    public void performVerify(ChunkInfoWorld chunkInfoWorld) throws ChunkVerifyException
Perform a chunkverify for the given object ignoring thge job schedule. An exception is thrown if another job is already running.


