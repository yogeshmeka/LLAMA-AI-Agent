# LLAMA AI Agent

An offline chatbot built in Python with `llama-cpp-python` and a local LLaMA `.gguf` model, running entirely inside a Jupyter Notebook. No internet connection and no API key once the model is downloaded.

## Why local

Everything runs on the machine. Nothing is sent to an external service, there is no per-token cost, and the model keeps working offline. That makes it usable for private documents and for environments where calling a hosted API is not an option.

## Requirements

| Requirement | Notes |
| --- | --- |
| Python 3.8+ | |
| Jupyter Notebook | |
| `llama-cpp-python` | Inference library |
| A `.gguf` model file | For example `llama-2-7b.Q2_K.gguf` |

## Installation

```bash
pip install llama-cpp-python
```

On macOS you may also need:

```bash
brew install cmake libomp
```

Then download a `.gguf` model, for example `llama-2-7b.Q2_K.gguf`, from a Hugging Face model repository.

## Usage

1. Open `LLAMA AI Agent.ipynb` in Jupyter.
2. Set `model_path` to point at your `.gguf` file.
3. Run the cells to start the chat loop.

```python
from llama_cpp import Llama

llm = Llama(model_path="/path/to/your/llama-2-7b.Q2_K.gguf")

while True:
    prompt = input("You: ")
    if prompt.lower() == "exit":
        break

    formatted_prompt = f"Q: {prompt}\nA:"
    response = llm(formatted_prompt, max_tokens=100, stop=["Q:", "\n"], echo=False)
    print("LLaMA:", response["choices"][0]["text"].strip())
```

## Sample session

```text
You: What is the capital of France?
LLaMA: Paris.

You: Who wrote Harry Potter?
LLaMA: J.K. Rowling.

You: exit
```

## Files

| File | Contents |
| --- | --- |
| `LLAMA AI Agent.ipynb` | Chatbot notebook |
| `Code Snippet.png` | Screenshot of the running chat loop |

## Tech

Python, llama-cpp-python, LLaMA, Jupyter.
