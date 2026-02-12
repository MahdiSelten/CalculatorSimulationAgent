Arithmetic Tool-Calling Agent 

This project implements a tool-aware LLM agent using LangChain that performs arithmetic calculations by strictly invoking predefined tools instead of answering directly.
The project uses an API agent from openrouter, referred to be, xiaomi/mimo-v2-flash.

The model is instructed to:
Always use tools for calculations
Perform multi-step operations sequentially
Respect exact tool parameter names
Avoid explaining tool usage
