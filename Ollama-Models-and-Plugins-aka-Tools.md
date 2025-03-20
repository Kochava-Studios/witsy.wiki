### About Models and Tools

Models **must** have been specifically trained in order to be able to use tools (aka plugins in Witsy). While most closed-source models from large providers are trained for that purpose, this is not necessarily the case with open-source models and therefore the models available through Ollama. If you are interested in reading about this topic, you can refer to:
* https://arxiv.org/abs/2302.04761
* https://cameronrwolfe.substack.com/p/teaching-language-models-to-use-tools

### Selecting a tool-compatible model

The first thing to check is that you are using a model that has been trained to use tools: in the [Ollama Models Library](https://ollama.com/search), such models carry a purple `tools` badge. You can also filter the list at the top by clicking the rounded `Tools` button. Examples:
* Model that supports tools: https://ollama.com/library/qwq
* Model that **does not support** tools: https://ollama.com/library/gemma3

### There is always a "but..."

But despite some Ollama models being advertised as being able to use tools, models are able to do that with more or less success based on the quality on their training, and their inherent capabilities (linked to their size most notably).

In order to use a tool, a model has to be able to do three things:
* "Decide" that it wants to use a tool
* Output the right instructions to trigger the tool
* Leverage the result of the tool execution

#### Decision

The decision is based on the (specificy of the) context and the description of the tools available to him. For instance it might be easier for a model to decide to use a `extract_webpage_content` tool when prompted to "summarize https://witsyai.com" rather than "summarize the landing page of the website of witsyai" (this is a purely illustrative example, tools might find it as easy in both cases).

So the only influence Witsy has for that decision to happen is the quality of the description of the tools: for instance the description of the `extract_webpage_content` is "Returns the text content a web page given a URL. Use this tool to get detailed information or summarize the content of a web page.". Some tools descriptions are customizable in `Settings` | `Advanced`.

#### Trigger

In order to tell Witsy to run a tool, the model has to output specific instructions. The exact format of those instructions vary from one vendor to the other (although most comply to the OpenAI specification for that matter). And once again the quality of the training might yield different results here. Specifically with Ollama models, it has been observed that some models may output those instructions as a normal response instead of a `tool_call` instruction. In that case, you may see a JSON block in the response of the model. There is no way for Witsy to know if the model intended to output JSON as a response of it failed to generate the correct instructions.

#### Leverage

There is generally no issues with that. Tools generally return a very simple JSON objects that models have no issue analyzing and extracting the contents from. That content is then injected into their context and used to generate their response.

### Conclusion

In summary, while many models, especially those from large providers, are trained to use tools effectively, the ability to utilize them varies based on the model’s training, size, and inherent capabilities. The key steps for a model to successfully use a tool involve deciding to use it, triggering the correct instructions, and leveraging the results to generate a meaningful response. By understanding these aspects and selecting models that are specifically trained for tool usage, users can enhance the effectiveness of their interactions with AI tools. Always consider the quality of training, tool descriptions, and the model's inherent strengths when choosing a model for your needs.