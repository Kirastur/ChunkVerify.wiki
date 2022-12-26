### /chunkverify start _world_|*
Starts the chunk verify for the given world. The chunk verify is running in the background. Progress messages are printed to the server console. You can use "*" if you want to check all worlds at once. The chunk verify checks the worlds in sequential order. If you try to start a new chunk verify job while another chunk verify is running, the new world is added to job list and executed after the current chunk verify has finished.

### /chunkverify cancel
Abort the current and all pending chunk verifys

### /chunkverify list
Get a list on all currently running (and scheduled) chunk verifys jobs

### /chunkverify info
Print the status of the current chunk verify job.

### /chunkverify worldborder _world_
Print the worldborder for the given world. You can use this command if you have set the chunkverify scan method to "worldborder" and want to take care that the worldborder is set correctly before starting the chunkverify.

### /chunkverify reload
Reloads the chunkverify configuration.

### /chunkverify help
Print out a list of possible actions for the /chunkverify command
