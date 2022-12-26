# Overview
The Config Manager is responsible for all configuration information. Normally this information is stored in the config.yml file inside the plugin's configuration directory. 

# API functions
### getCurrentConfig
    public ConfigSection getCurrentConfig()
Get the current config.

### replaceConfig
    public void replaceConfig(ConfigSection newConfigSection) throws ChunkVerifyException
Replace the current config with a new one.

### reloadConfig
    public void reloadConfig() throws ChunkVerifyException
Reload the configration by reading the plugin's config.yml file.
