Welcome to the ToxPipe wiki!
Below are a few helpful links for getting started. These links may also be accessed at the main [ToxPipe Dashboard](https://toxpipe.niehs.nih.gov/).

# ToxPipe Components
## Documentation and References
* [Manuscript on Overleaf (current)](https://overleaf.niehs.nih.gov/project/684c44d858d8bea115d92b2e)
* [Manuscript on Word](https://nih.sharepoint.com/:w:/r/sites/NIEHS-ToxPipeTeam/Shared%20Documents/General/Manuscripts/ToxPipe%20-%20Frontiers%20in%20Computational%20Toxicology%20Manuscript_20240919.docx?d=w2fc86e785b024fec9e5778f6cb6846f2&csf=1&web=1&e=94sfRd)
* [ToxPipe Evaluations Documentation](https://niehs.github.io/ToxPipe-Model-Comparison/) - Documentation for model evaluation including scores, tests ran, and methodology
## Applications
* [ToxPipe LiteLLM](https://litellm.toxpipe.niehs.nih.gov/) - API for programmatic access to ToxPipe models
* [ToxPipe LibreChat](https://chat.toxpipe.niehs.nih.gov/) - ChatGPT-like interface for conversing with ToxPipe models
* [ToxPipe Langflow](https://db.toxpipe.niehs.nih.gov/) - Tracking and debugging model behavior and expenses (will eventually be moved to https://flows.toxpipe.niehs.nih.gov/)
* [ToxPipe Langfuse](https://langfuse.toxpipe.niehs.nih.gov/) - Utility for logging, auditing, and management of queries
* [ToxPipe API](https://rstudio.niehs.nih.gov/toxpipe-api/docs) - API for creating and running AI agents with tool support and for performing AI-driven RAG/literature searches
* [ToxPipe Evaluations](https://rstudio.niehs.nih.gov/tox-eval/) - Application for running and evaluating ToxPipe models and agents

## Infrastructure
* GPU server (ehsdttlp30.niehs.nih.gov) - must be on NIEHS VPN to access. Hosts: Dashy, LiteLLM, LibreChat, MongoDB, ChromaDB
    * MongoDB - Stores LibreChat history, Dockerized
    * ChromaDB - Stores text embeddings for RAG search, Dockerized
* [NIEHS Posit Connect server](https://rstudio.niehs.nih.gov/connect/) - Hosts: ToxPipe API, ToxPipe Evaluations app, ChemBioTox API
* Postgres server (ehsdtt031535.niehs.nih.gov) - Hosts: ChemBioTox, history for ToxPipe agents

## Related Projects and Work
* [ChemBioTox API](https://github.com/NIEHS/chembiotox-api) - API for programmatic access to the ChemBioTox database, accessed by ToxPipe agents
* [ChemCrow](https://github.com/ur-whitelab/chemcrow-public) - LangChain-based package for LLM-based chemical work, ToxPipe was based on this
* [ChEMBL](https://www.ebi.ac.uk/chembl/) - Database of chemical, bioactivity, and genomic data, used in ToxPipe's RAG search
* [InterCiteR](https://github.com/NIEHS/InterCiteR) - AI tool for getting citations
* [LBAT](https://github.com/NIEHS/LBAT) - REST API for querying BioC PubMed article data
* [NTP publications](https://ntp.niehs.nih.gov/publications) - Toxicity/technical/research reports from the NTP, used in ToxPipe's RAG search
* [ToxPipe evaluations](https://github.com/NIEHS/ToxPipe-Model-Comparison) - Repository for ToxPipe model evaluation code