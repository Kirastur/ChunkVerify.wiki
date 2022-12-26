# Overview
This object represents a chunkverify job. You must execute the chunkverify with the API functions "performVerify" or "addJobToQueue". All statistic counters are readable during and after the chunkverify process. To generate an instance of this object, you would normally use the API-function "createChunkInfoWorld".

### ChunkInfoWorld
    public ChunkInfoWorld(Plugin plugin, World world, ConfigSection configSection)
Constructor if you manually want to create a new ChunkInfoWorld-Object.

### getWorld
    public World getWorld()
Get the world this ChunkInfoWorld-object is for.

### getConfigSection
    public ConfigSection getConfigSection()
Get the configuration this ChunkInfoWorld-Object is running with.

### isRunning
    public boolean isRunning()
Check if this job is currently running (this means the phase is SCANNING, FILLING, CALCULATING or ANALYZING)

### getPhase
    public ChunkInfoPhase getPhase()
Get the phase this job is in.

### getBorder
    public ChunkInfoBorder getBorder()
Get the Minecraft WorldBorder for this world.

### getStartTime
    public Instant getStartTime()
Get the time this job was started.

### getEndTime
    public Instant getEndTime()
Get the time this job was finished.

### public int errorCount
    public int errorCount()
Get the number of chunk erros detected during the analyze-phase. This may be zero if the Minecraft server has cought all exceptions and has handled them internally.

### scannedCount
    public int scannedCount
Number of chunks the job has scanned so far.

### generatedCount
    public int generatedCount()
Number of chunks the Minecraft server has generated during analyzis. This may be zero if the Minecraft server did not report them.

### analyzedCount
    public int analyzedCount()
Number of chunks the job has analyzed so far.

### insideCount
    public int insideCount()
Number of chunks the job has identified as "inside" during "crawl"-scan.

### newChunkCount
    public int newChunkCount()
Number of chunks the job has identified as "new" during "fill"-scan.

### size
    public int size()
Size of the chunks in the object's list

### getChunkInfoElements
    public List<ChunkInfoElement> getChunkInfoElements()
Get a list of all chunk objects this job is handling. This list was filled in the scan-phase and processed during the analyse-phase.

### getFrameSize
    public int getFrameSize()
Get the frame-size for inside-detection after "crawl"-scan.

### findChunkInfoElement
    public ChunkInfoElement findChunkInfoElement(int chunkX, int chunkZ)
Get the chunk-object for the chunk with the given coordinates.

### cancel()
    public void cancel()
Cancel the current job.
