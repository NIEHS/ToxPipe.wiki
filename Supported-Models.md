The following are a list of all AI models that are currently supported by the NIEHS deployment of ToxPipe. All models on this page are served via LiteLLM and are thus accessible using the Azure OpenAI schema. Supported subsets of these models are available via the LibreChat and ToxPipe API applications. Each model is formatted as follows:
* `model-name` | host/location

The model name on the left is the exact way the name must be typed to correctly access the model via the LiteLLM API.

## AI21 Labs Models
* `ai21-jamba-1.5-mini` | AWS Bedrock
* `ai21-jamba-1.5-large` | AWS Bedrock
 
## Amazon Models
* `amazon-nova-premier` | AWS Bedrock
* `amazon-nova-pro` | AWS Bedrock
* `amazon-nova-lite` | AWS Bedrock
* `amazon-nova-micro` | AWS Bedrock
* `amazon-titan-text-premier` | AWS Bedrock

## Anthropic Claude Models
* `claude-4.5-haiku` | AWS Bedrock
* `claude-4.5-sonnet` | AWS Bedrock
* `claude-4.1-opus` | AWS Bedrock
* `claude-4-sonnet` | AWS Bedrock
* `claude-4-opus` | AWS Bedrock
* `claude-3-7-sonnet` | AWS Bedrock
* `claude-3-5-sonnet-v2` | AWS Bedrock
* `claude-3-5-haiku` | AWS Bedrock
* `claude-3-5-sonnet` | AWS Bedrock
* `claude-3-opus` | AWS Bedrock
* `claude-3-sonnet` | AWS Bedrock
* `claude-3-haiku` | AWS Bedrock
* `claude-v2.1` | AWS Bedrock
* `claude-instant` | AWS Bedrock

## Azure OpenAI Models
* `azure-gpt-5` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-5-mini` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-5-nano` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-5-chat` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-o4-mini` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-o3` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-o3-mini` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-o1` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-o1-preview` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-o1-mini` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-4-5-preview` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-4-1` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-4-1-nano` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-4o` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-4o-mini` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-4-turbo-preview` | https://toxpipe-chat.openai.azure.com
* `azure-gpt-4` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-3.5-turbo` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-3.5-turbo-16k` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-4-32k` | Azure - https://toxpipe-chat.openai.azure.com
* `azure-gpt-4-turbo-20240409` | Azure - https://toxpipe-chat.openai.azure.com

## Cohere Models
* `cohere-command-r-plus` | Azure - https://toxpipe-chat.openai.azure.com

## Google Gemini Models
* `gemini-2.5-flash` | Google Cloud / Vertex AI
* `gemini-2.5-pro` | Google Cloud / Vertex AI
* `gemini-2.0-flash-exp` | Google Cloud / Vertex AI
* `gemini-1.5-pro` | Google Cloud / Vertex AI
* `gemini-1.5-flash` | Google Cloud / Vertex AI

## Meta Llama Models
* `llama4-scout-17b-instruct` | AWS Bedrock
* `llama3-3-70b` | AWS Bedrock - note: requires inference profile to use: us.meta.llama3-3-70b-instruct-v1:0
* `llama3-2-90b` | AWS Bedrock - note: requires inference profile to use: us.meta.llama3-2-90b-instruct-v1:0
* `llama3-2-11b` | AWS Bedrock - note: requires inference profile to use: us.meta.llama3-2-11b-instruct-v1:0
* `llama3-1-405b` | AWS Bedrock 
* `llama3-1-70b` | AWS Bedrock 
* `llama3-1-8b` | AWS Bedrock 
* `llama3-70b` | AWS Bedrock 
* `llama3-8b` | AWS Bedrock 
* `llama2-13b` | AWS Bedrock 
* `llama2-70b` | AWS Bedrock 

## Mistral AI Models
* `mistral-large` | AWS Bedrock
* `mistral-large-2` | AWS Bedrock
* `mistral-7b-instruct` | AWS Bedrock
* `mixtral-8x7b-instruct` | AWS Bedrock

## Ollama Models
* `ollama-llama3` | Ollama on local GPU server (ehsdttlp30:11434)
* `ollama-llama3-70b` | Ollama on local GPU server (ehsdttlp30:11434)
* `ollama-llama3.1-70b` | Ollama on local GPU server (ehsdttlp30:11434)
* `openbiollm-llama3-70b` | Ollama on local GPU server (ehsdttlp30:11434)
* `ollama-reflection` | Ollama on local GPU server (ehsdttlp30:11434)

## Embedding Models (Assorted Providers)
* `text-embedding-3-small` | Azure - https://toxpipe-chat.openai.azure.com
* `text-embedding-3-large` | Azure - https://toxpipe-chat.openai.azure.com
* `text-embedding-ada-002` | Azure - https://toxpipe-chat.openai.azure.com
* `mxbai-embed-large` | Ollama on local GPU server (ehsdttlp30:11434)
* `ollama-nomic-embed-text` | Ollama on local GPU server (ehsdttlp30:11434)
* `ollama-stella-en-1.5b-v5` | Ollama on local GPU server (ehsdttlp30:11434)
