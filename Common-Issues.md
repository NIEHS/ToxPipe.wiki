# Common considerations
Start here if your agent/model is not behaving as intended:
* Prompt engineering can make a big difference. If a model is behaving too rigidly or ignoring your input, try relaxing or changing the prompt supplied to it. Some models may attempt to follow their instructions too strictly or literally, causing them to behave unexpectedly.
* If your model is not outputting in a certain format (e.g., JSON, list, etc.), try switching to a different model - not all models support this type of behavior.

# Problems Accessing ToxPipe Tools

# Problems Using Models
## Publisher Model <model name> was not found or your project does not have access to it.
This error indicates that the model you are attempting to access is either not supported by or no longer available (if once supported by ToxPipe) to ToxPipe. Try a different model type.

# Prompt/query considerations
LLMs are AI language models - although they may produce content that _appears_ humanlike, they do not "think" in the same way humans do to generate it. Instead, they follow idiosyncrasies that may seem counterintuitive to how a human might solve a problem and thus might require one to change a prompt to better align with what the AI might understand. This section will cover common issues related to prompting and possible solutions.

## The model doesn't understand my uploaded document
* Due to current architecture limitations, LLMs do not preserve the structure of an uploaded file. Therefore, they do not understand how to refer to individual pages of documents by page number or individual sections by title. We recommend editing your queries to be more context/content-based rather than structure/page-based. For example:

`Analyze the Authors section from pages 3-4 and give me a list of all the contributing authors listed there.`

Should instead be:

`Give me a list of all the contributing authors in this paper.`
