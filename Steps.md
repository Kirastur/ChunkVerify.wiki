The ChunkVerify process has several steps (sometimes called phases). Not all steps are executed in all [[scan methods]].

### READY
The chunkverify job was created and is ready to start. Perhaps it is waiting in the queue for another chunkverify job to be finished.

### SCANNING
The chunkverify is reading the world's metadata to build a list of generated chunks he must check later.

### FILLING
The chunkverify is using a mathematical algorithm to add additional chunks to the list (in scan method "fill").

### CALCULATING
Based on the list it derives the chunks to be checked (e.g. remove the border chunks in the scan method "crawl").

### ANALYZING
Load the chunks so Minecraft can verify them.

### FINISHED
The chunkverify job has finished. 

### CANCELLED
The chunkverify job was cancelled.
