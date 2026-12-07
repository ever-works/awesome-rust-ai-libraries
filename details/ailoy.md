## Overview

Ailoy is an open-source SDK for building AI agents in your own code. Each agent gets its own Linux microVM as a sandbox, through the virtx crate, so it can install software, write and run code and keep files without touching the host.

## Features

- Rust crate with Python and Node.js bindings
- Runs on Linux, Windows and macOS
- Per-agent microVM sandbox built on libkrun through virtx, with no separate VM daemon
- GPU access inside the VM through Vulkan
- Models through coding CLIs, provider APIs or self-hosted servers such as vLLM, llama-server and Ollama
- Browser use, web search and fetch tools, MCP servers and skills

## License

Apache-2.0.
