The purpose of this plugin is to command Minecraft to load each existing chunk. In most cases Minecraft detects any error during loading and tries to fix them. This plugin dos not perform chunk fixes on its own, it only triggers the Minecraft server to do so.

To achieve this, ChunkVerify builds a list of used chunks and load them. The difficulty is to detect all needed chunks and to load them sequentially without overhelming the Minecraft server.

The ChunkVerify process has several steps. Not all steps are executed in all [[scan methods]].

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
