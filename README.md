#News Analyzer

## Overview
This project implements a local, open-source alternative to proprietary AI models like OpenAI's GPT series using the 'gpt-oss:20b' model via Ollama. It provides a Gradio-based web interface for analyzing news articles, generating headlines, summaries, and extracting key entities. The solution addresses the problem of dependency on closed-source, cloud-based AI services by enabling offline, privacy-focused, and cost-free inference on local hardware. It solves challenges such as high API costs, data privacy concerns, and latency issues associated with remote APIs, while handling truncated or incomplete responses through robust error management.

## Features
- **Model Integration**: Uses Ollama to run the 'gpt-oss:20b' model locally for text generation.
- **News Analysis**: Generates concise headlines, summaries, and key entities from input news articles.
- **Random Article Loading**: Fetches random news articles from a dataset for quick testing.
- **Error Handling**: Manages model errors, JSON parsing issues, and timeouts with retries.
- **Gradio UI**: User-friendly interface for inputting articles, viewing outputs, and loading random samples.
- **Caching**: Caches responses to optimize repeated queries.

## Problem Solved
This solution tackles several key problems in AI-driven news processing:
- **Dependency on Proprietary APIs**: Eliminates reliance on services like OpenAI, reducing costs and vendor lock-in.
- **Data Privacy**: Runs entirely locally, ensuring sensitive news data isn't sent to external servers.
- **Latency and Availability**: Provides faster, always-available inference without internet dependency or API rate limits.
- **Truncated Responses**: Handles incomplete model outputs with error checking and fallback messages.
- **Accessibility**: Makes advanced NLP tasks (headline generation, summarization, entity extraction) available on consumer hardware via Ollama's efficient model serving.

## Prerequisites
- Python 3.8+
- Ollama (installed via the script)
- Gradio
- Subprocess, JSON, Time, Random, Typing libraries (standard in Python)

## Installation

1. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   cd openai-oss-gpt20b-news-analyzer
   ```

2. **Install Dependencies**:
   ```bash
   pip install gradio
   ```
   - The script handles Ollama installation and model pulling.

3. **Run the Script**:
   ```bash
   python openai_oss_gpt20b.py
   ```
   - This starts the Ollama server, pulls the 'gpt-oss:20b' model (may take time due to size), and launches the Gradio app.

## Usage

1. **Launch the App**:
   - Run the script to open a Gradio interface (accessible via browser, e.g., http://127.0.0.1:7860).

2. **Analyze a News Article**:
   - Paste a news article into the "News Article Text" textbox.
   - Click "Analyze Article" to generate:
     - Headline
     - Summary
     - Key Entities (comma-separated)

3. **Load Random Article**:
   - Click "Load Random Article" to populate the textbox with a sample from the dataset.

4. **Testing**:
   - The script includes status checks for Ollama and model availability.
   - For testing truncated files or errors, the system provides fallback messages like "Could not generate headline."

## Project Structure
- **`openai_oss_gpt20b.py`**: Main script for Ollama setup, model querying, and Gradio interface.
- **Dataset**: Assumes a list of news articles (e.g., `dataset` variable); extend as needed.

## Configuration
- **Model**: 'gpt-oss:20b' (change in script if using alternatives).
- **Prompts**: Customizable system prompts for headline, summary, and entity generation.
- **Retries**: Set to 3 by default for handling transient errors.
- **Temperature**: Adjustable (default 1.0) for response creativity.

## Notes
- The model pull may timeout for large models; this is handled gracefully.
- Ensure sufficient RAM/CPU for running the 20B parameter model locally.
- Outputs are JSON-parsed; errors in model response are caught and displayed.
- Today's date and time: 02:48 PM IST on Wednesday, August 20, 2025.

## Troubleshooting
- **Ollama Not Starting**: Check installation script output; ensure port availability.
- **Model Pull Fails**: Verify internet connection; large models may require patience.
- **No JSON in Response**: Adjust prompts or temperature for better structured outputs.
- **Truncated Files**: The system detects and handles incomplete responses with error messages.

## Contributing
Contributions welcome! Submit PRs for UI enhancements, additional NLP tasks, or model optimizations.

## Future Scope
- **End-to-End News Summarization**: In future iterations, this system can be expanded to provide a complete end-to-end news summarization pipeline. This would include automated article ingestion from various sources, real-time summarization with enhanced context awareness, and multi-lingual support, leveraging the scalability of the 'gpt-oss:20b' model. This enhancement would position it as a robust tool for news aggregation platforms, offering concise summaries tailored to user preferences.
