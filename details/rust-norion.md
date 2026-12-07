## Overview

rust-norion is a research prototype of an inference control layer written in Rust. It works around an LLM rather than inside it: routing, memory, reflection, device adaptation and backend boundaries for LLM and agent workflows. It is not a production inference kernel.

## Features

- Routing and layered scheduling of requests
- KV and gist memory, with experience replay
- Reflection and drift gates
- Gated, auditable self-modification with preview and rollback
- Built-in local runtime, external command runtime and remote model backends
- Benchmark and gate checks, plus a CLI protocol shell

## Notes

Documentation is mostly in Chinese. The project is meant for research use.

## License

GPL-3.0.
