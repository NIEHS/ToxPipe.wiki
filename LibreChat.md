# About
LibreChat is an open-source, ChatGPT-like graphical interface for interacting with LLMs.

The NIEHS deployment of LibreChat is available [here](https://chat.toxpipe.niehs.nih.gov).

The full LibreChat documentation is available [here](https://www.librechat.ai/docs).

The LibreChat GitHub repository is available [here](https://github.com/danny-avila/LibreChat).

# Agents

## Uploading Files With Agents
You may upload a file to an agent to be used in a file search.
1. Select an agent or create a new agent.
2. Ensure the **Enable File Search** option is checked, and click **Upload for File Search** and select one or more files to upload.

![agent upload file](https://github.com/NIEHS/ToxPipe/blob/main/docs/agent-file-upload.png)

3. The agent should now have knowledge of this document. You may query the LLM, and it will conduct a file search to find relevant information across its known files to respond to the query.

![querying agent](https://github.com/NIEHS/ToxPipe/blob/main/docs/agent-query.png)
