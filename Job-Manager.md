# Overview
The Job Manager is maintaining a list of chunkverify jobs and executes them sequentially.

# API functions
### hasJobs
    public boolean hasJobs()
Returns "true" if there are any jobs in the list, "false" if not.

### getJobs()
    public List<ChunkInfoWorld> getJobs()
Get the list of jobs. See `/chunkverify list` command.

### addJobToQueue
    public void addJobToQueue(ChunkInfoWorld chunkInfoWorld)
Adds a new job to the list. If this is the first job, it will executed automatically. If there are other jubs running, the job will remain on the list in state "ready", waiting for his turn.

### verifyWorld
    public void verifyWorld(World world)
Same as "addJobToQueue", but with a "world" object as input. The "ChunkInfoWorld" is generated automatically.

### cancelAll()
    public void cancelAll()
Cancel all running jobs. Use `ChunkInfoWorld.cancel()` if you want to cancel a specific job.

