# Ailoy

## Overview

Ailoy is an open-source SDK for building AI agents in your own code. Each agent gets a Linux microVM of its own as its sandbox, powered by virtx, so it can install software, write and run code and keep files without touching the host.

## Features

- Rust crate with Python and Node.js bindings
- Runs on Linux, Windows and macOS
- Per-agent microVM sandbox built on libkrun through virtx, with no separate VM daemon
- GPU access inside the VM via Vulkan
- Models through the Claude Code, Codex or Gemini CLI by default, or through provider APIs, Amazon Bedrock, OpenRouter and self-hosted servers (vLLM, llama-server, Ollama, LM Studio)
- Browser use, web search and fetch tools, MCP servers and skills

## Pricing

Free and open-source (Apache-2.0).
