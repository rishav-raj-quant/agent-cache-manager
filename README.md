# Agent Cache Manager — Prompt Layout and Context Compaction

This repository contains three Python helpers for organizing agent prompts and experimenting with Gemini context caching.

## Components

### AgentContextSplitter

Builds a prompt with a system instruction, optional reference text and tool descriptions first, followed by conversation history and the current query. This makes the intended static and dynamic sections visible in the prompt string. It does not itself create a provider-side cache or guarantee cache hits.

### EpisodicSummaryCompactor

When a conversation exceeds a configured number of turns, it sends the older middle turns to Gemini for summarization if a Google API key is configured. Without a key, it inserts a clearly labelled mock summary. The summary may omit details, so inspect it before relying on it as memory.

### GeminiContextCacheManager

Reads a local UTF-8 text file and attempts to create a Gemini CachedContent entry through the Google Generative AI SDK. It records the returned identifier and expiry time in local process memory. If no key is configured or the API call fails, it creates a local mock record instead. A mock record is not a Google cache.

The current implementation does not support PDF parsing, binary files, remote cache-status polling or automatic use of the returned cache ID in a model-generation call.

## Install and run

Install dependencies:

    pip install -r requirements.txt

Create a .env file if you want to test the Gemini API path:

    GOOGLE_API_KEY=your_api_key

Run the example:

    python demo.py

The demo creates a temporary text file and removes it when it finishes. It reports whether the cache record was created remotely or locally in mock mode.

## Important limitations

- The prompt splitter only changes string layout; it does not measure cache hits.
- The summary compactor can lose details and should not replace source conversation records.
- The context cache manager's local metadata is not a live view of Google's cache service.
- No token-savings percentage or billing reduction has been measured in this repository.
- The Gemini SDK method and model availability should be checked against current provider documentation before use.
- The demo sends conversation text and file content to Google when the API path is enabled. Do not use private or sensitive data without appropriate authorization.
- The repository does not currently include an automated test suite.

This is a small integration experiment, not a production memory or caching framework.
