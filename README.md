
# GAIA Agent: Hugging Face Agents Course, Unit 4

An AI agent built with smolagents (`CodeAgent`) that answers level 1 questions
from the GAIA benchmark. It runs entirely on Google Colab and the Gemini API free tier.

## Result

**90% (18/20)** on the Unit 4 final assessment (December 30, 2026).

![Assessment result](resultado.png)

Answers were collected over several runs, with retries and agent improvements
for the questions that failed at first.

## How it works

- **Models:** Gemini 3.5 Flash-Lite as the main model, with larger Flash models for image and video tasks
- **Tools:** web search, web page and PDF reader, YouTube video analysis
- **File handling:** audio transcription with faster-whisper, Excel with openpyxl, Python script execution
- **Reliability:** saved progress, answer validation, retries and fallback models

## What I learned

- Validate answers before caching them
- Design around rate limits and 503 errors
- Give the agent purpose-built tools instead of relying on search snippets

## Usage

1. Open `agent.ipynb` in Google Colab.
2. Add the `GEMINI_API_KEY` and `HF_TOKEN` secrets.
3. Request access to the `gaia-benchmark/GAIA` dataset.
4. Run the cells in order.
