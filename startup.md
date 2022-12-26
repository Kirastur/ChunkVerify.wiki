# Overview
The "startup" configuration is only read at startup. It contains setting about the general plugin behaviour.

# Parameters in the section "startup"
## passiveMode
_Default: false_

In normal operation mode the ChunkVerify plugin initialize the Java objects on startup and register itself for the API. If you are an advanced software developer and and want to build you own Java objects on top of ChunkVerify, you neeed a custom [[Orchestrator]]. Since only one orchestrator can register ifself as an API, you must inhibit the out-of-the-box orchestrator to do this. This is controlled by setting the passiveMode.

