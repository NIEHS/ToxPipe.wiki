# Backend
## [docker-compose.yml](https://github.com/NIEHS/ToxPipe/blob/main/src/web/docker-compose.yml.example)
```docker-compose.yaml``` Defines the basic services available in ToxPipe. Rather than editing ```docker-compose.yaml``` directly, you should edit ```docker-compose.override.yaml```, which should be in the same directory as ```docker-compose.yaml```.

## [docker-compose.override.yml](https://github.com/NIEHS/ToxPipe/blob/main/src/web/docker-compose.override.yml.example)
The file ```docker-compose.override.yaml``` exists alongside ```docker-compose.yaml``` and is meant to allow a user to provide additional configuration options without needing to modify the original configuration file. An option specified in ```docker-compose.override.yaml``` will **override** the option of the same name if it is already specified in ```docker-compose.yaml```. If the option is not specified in ```docker-compose.yaml```, then the option from ```docker-compose.override.yaml``` will be added to the overall configuration. 

## [.env](https://github.com/NIEHS/ToxPipe/blob/main/src/web/.env.example)
The ```.env``` file stores all environment variables used by the various applications of the ToxPipe ecosystem.

## [user-data/conf.yml](https://github.com/NIEHS/ToxPipe/blob/main/src/web/user-data/conf.yml.example)
The ```user-data/conf.yml``` file is the main configuration file for ToxPipe's [Dashy](https://dashy.to/) dashboard.

## [.litellm/litellm-config.yaml.example](https://github.com/NIEHS/ToxPipe/blob/main/src/web/.litellm/litellm-config.yaml.example)
The ```.litellm/litellm-config.yaml.example``` file is the main configuration file for ToxPipe's LiteLLM API instance. ToxPipe currently supports models from Amazon Web Services, Azure, Vertex AI, and Ollama.