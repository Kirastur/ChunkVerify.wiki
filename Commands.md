### /chunkverify start _world_|*
Starts the chunk verify for the given world. The chunkverify is running in the background. Progress messages are printed to the server console. You can use "*" if you want to check all worlds at once. The chunkverify checks the worlds in sequential order. If you try to start a new chunkverify job while another chunkverify is running, the new world is added to job list and executed after the current chunkverify has finished.

### /chunkverify cancel
Abort the current and all pending chunkverifys.

### /chunkverify list
Get a list on all currently running (and scheduled) chunkverify jobs.

### /chunkverify info
Print the status of the current chunkverify job.

### /chunkverify worldborder _world_
Print the worldborder for the given world. You can use this command if you have set the chunkverify scan method to "worldborder" and want to take care that the worldborder is set correctly before starting the chunkverify.

### /chunkverify reload
Reloads the chunkverify configuration.

### /chunkverify help
Print out a list of possible actions for the /chunkverify command
