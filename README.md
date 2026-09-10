# Python Coding Agent

A lightweight coding agent built in Python exploring LLM function calling, sandboxed filesystem operations, and autonomous feedback loops. Powered by [Boot.dev](https://boot.dev).

## Overview

This project implements an agentic ReAct (Reason + Act) loop using OpenRouter and the OpenAI Python SDK. The agent receives a coding objective, inspects the codebase using tool calls, executes modifications, and runs tests iteratively until the task is solved.

### Core Architecture

- **Tool Calling:** Structured JSON schemas exposing file inspection, writing, and execution functions to the LLM.
- **Sandboxed Execution:** Path traversal guards (`os.path.commonpath`) restricting operations to the target directory.
- **Context Guardrails:** Character truncation (`MAX_CHARS`) preventing token window overflow on large reads.
- **Iteration Limits:** Bounded loop (`MAX_ITERS`) preventing runaway execution.

## Prerequisites

- Python 3.12+
- [`uv`](https://docs.astral.sh/uv/)
- OpenRouter API key

## Setup

1. Copy the environment configuration:

   ```bash
   cp .env.example .env
   ```

2. Add your OpenRouter API key to `.env`:

   ```env
   OPENROUTER_API_KEY="your_openrouter_api_key_here"
   ```

3. Install dependencies:

   ```bash
   uv sync
   ```

## Usage

Run the agent with a task prompt:

```bash
uv run main.py "Run the calculator tests and fix any failing tests."
```

Flags:

- `--verbose`: Prints token counts and function call arguments.

## Certificate & Profile

- **Boot.dev Profile:** [boot.dev/u/thejoceph](https://www.boot.dev/u/thejoceph)
- **Course Certificate:** _(Will be linked upon verification)_
