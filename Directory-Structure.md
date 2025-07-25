This page outlines the directory structure of all ToxPipe-related assets on the NIEHS GPU server (ehsdttlp30). This may be helpful for located where a specific part of the ToxPipe ecosystem is located.

To access the GPU server, use ```ssh ehsdttlp30``` when **connected to the VPN**. You may need to have an account made on that server before you can access it.

# ToxPipe Directory Structure
```
ehsdttlp30/
|    toxpipe/
|    |    LibreChat/
|    |    |    .devcontainer/
|    |    |    .github/
|    |    |    .husky/
|    |    |    .litellm/                  : Configuration for LiteLLM instance 
|    |    |    .vscode/
|    |    |    api/
|    |    |    client/
|    |    |    config/
|    |    |    data-node-from-trey/        : MongoDB database persistent storage (chat/agent history), this is bound to the mongodb Docker container as a volume
|    |    |    e2e/
|    |    |    helm/
|    |    |    images/
|    |    |    init-db.sh/
|    |    |    logs/
|    |    |    meili_data_v1.12/
|    |    |    packages/
|    |    |    redis/
|    |    |    uploads/
|    |    |    utils/
|    |    |    .dockerignore
|    |    |    .env                        : config for LibreChat, specify environment variables needed by LibreChat here 
|    |    |    .gitignore
|    |    |    .prettierrc
|    |    |    .tool-versions
|    |    |    bun.lockb
|    |    |    CHANGELOG.md
|    |    |    docker-compose.override.yml : Docker settings, will override settings in docker-compose.yml and append if not in docker-compose.yml
|    |    |    docker-compose.yml          : main Docker settings file, don't edit directly
|    |    |    Dockerfile                  : Dockerfile for building the "api" image, which corresponds to the LibreChat instance
|    |    |    Dockerfile.multi
|    |    |    eslint.config.mjs
|    |    |    librechat.yaml              : config for LibreChat, specify models to use and where to find them/where they are hosted
|    |    |    LICENSE
|    |    |    package-lock.json
|    |    |    package.json
|    |    |    rag.yml                     : unused?
|    |    |    README.md                   : LibreChat README 
```