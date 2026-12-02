# LLM Fundamentals

Three Python exercises covering chat, structured output, and tool calling with the OpenAI API.

## Problem

Explore how to carry conversational context, validate model output, and use external data in a response.

## Tech stack

Python, OpenAI SDK, Pydantic, Requests, python-dotenv

## Features

The exercises demonstrate multi-turn conversation, streaming, token usage, schema-constrained output, and a weather lookup tool.

## Approach

The structured-output example parses into Pydantic models. The weather demo executes model-requested lookups against OpenWeatherMap.

## Run locally

Clone the repository and create a virtual environment.

```bash
git clone https://github.com/Sunkara-saivardhan/llm-s_fundametals.git
cd llm-s_fundametals
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Use Python 3.10+. Before running, configure `OPENAI_API_KEY` in a local `.env` file. The weather demo also needs `OPENWEATHER_API_KEY`. The scripts can be run individually.

```bash
python 1.llm_basic.py
python 2.structured_output.py
python 3.tool_call.py
```

## Project structure

`1.llm_basic.py` covers chat and streaming, `2.structured_output.py` covers schemas, and `3.tool_call.py` runs the weather demo.

## Screenshot

<!-- Add a screenshot in docs/ or assets/ and link it here. -->

_Sample structured response from the CLI to be added._
