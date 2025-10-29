# About
The ToxPipe API is an API developed using [FastAPI](https://fastapi.tiangolo.com/) that allows a user to create and query AI agents using the models available in the ToxPipe ecosystem. These agents have tools that access the [ChemBioTox](https://github.com/NIEHS/ChemBioTox-API) [API](https://rstudio.niehs.nih.gov/chembiotox-api/), which supplements the model's training knowledge with predicted and experimental data for over 1 million chemicals. Additionally, the ToxPipe API allows users to query an AI model or agent with additional support for a literature or RAG search. The literature search retrieves relevant scientific literature from PubMed from which the model synthesizes its response. The RAG search supplies the model or agent with text embeddings generated from the [National Toxicology Program (NTP)](https://ntp.niehs.nih.gov/publications) and [ChEMBL](https://www.ebi.ac.uk/chembl/) from which it synthesizes its response.

# Availability
The NIEHS deployment of the ToxPipe API can be found [here](https://rstudio.niehs.nih.gov/toxpipe-api/). Code pertaining to the API can be found [here](https://github.com/NIEHS/ToxPipe/tree/main/src/toxpipe-api).

# Supported models
A subset of the available models in ToxPipe have been tested with the ToxPipe API and are confirmed as supported. 

## Supported
These models are confirmed as working properly with the ToxPipe API.
- azure-gpt-5
- azure-gpt-5-mini
- azure-gpt-5-nano
- azure-gpt-o4-mini
- azure-o3
- azure-o3-mini
- azure-o1
- azure-gpt-4-1
- azure-gpt-4-1-nano
- azure-gpt-4o 
- azure-gpt-4o-mini
- gemini-2.5-flash
- gemini-2.5-pro
- llama4-scout-17b-instruct
- mistral-large-2
- mistral-7b-instruct
- mixtral-8x7b-instruct
- claude-4.5-haiku
- claude-4.1-opus
- claude-4-sonnet
- claude-4-opus
- azure-gpt-5-chat
- amazon-nova-premier

## Partially supported / in-development
These models may occasionally work with the ToxPipe API: development into understanding and fully supporting these models is ongoing. At the moment, expect performance to be inconsistent and errors to occur as these models do not always use available tools or generate correctly-formatted output.
- claude-4.5-sonnet (seems to have strict content moderation that gets flagged by chemical-related questions)
- amazon-nova-lite
- amazon-nova-pro
- llama3-3-70b (calls chains of tools in a nested way: e.g., QueryCTDGenes(Name2DTXSID(xxxxxx)))

## Unsupported, future support possible
These models are currently unsupported by the ToxPipe API and may not work properly. These models hypothetically could work with the ToxPipe API, but this functionality is not under active development.
- llama4-maverick-17b-instruct - `last message needs to be user`
- llama3-2-90b - `last message needs to be user`
- llama3-2-11b - `last message needs to be user`
- mistral-large - `last message needs to be user`
- ai21-jamba-1.5-large - `last message needs to be user`
- ai21-jamba-1.5-mini - `last message needs to be user`
- azure-o3-pro - `tools[0].name error `
- cohere-command-r-plus - `invalid parameter combination`

## Unsupported, incompatible
These models were not designed to support tool calls and thus are not supported by ToxPipe API.
- azure-o3-deep-research
- azure-o1-mini