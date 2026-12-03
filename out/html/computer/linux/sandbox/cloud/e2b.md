---
type: Software
resource: https://e2b.dev
tags:
  - ai
  - agents
  - sandbox
  - cloud
  - firecracker
  - microvm
sources:
  - resource: https://e2b.dev
    title: E2B Website
  - resource: https://github.com/e2b-dev/E2B
    title: E2B GitHub Repository
updated: "2026-12-03"
---

# E2B

[E2B](https://e2b.dev) is an open-source (Apache-2.0) cloud sandbox platform that provides isolated Linux Firecracker microVMs for running AI-generated code, shell commands, browsers, and tools.

## Architecture

- **Firecracker microVMs**: Each sandbox runs in its own hardware-virtualized microVM with a dedicated Linux kernel and ~150 ms startup from snapshots.
- **`envd` in-VM daemon**: Runs inside each sandbox to expose command execution (including streaming stdout/stderr and PTY terminals), filesystem operations, and port forwarding over HTTP/Connect.
- **Control plane & templates**: Manages sandbox lifecycles via a REST API (`api.e2b.app`) and builds reusable sandbox environments from custom container/Dockerfile templates.

## Key Features

- **Stateful pause, resume, and forking**: Snapshots both memory and disk so multi-turn agent sessions can pause between turns and resume later (including auto-resume on incoming traffic) or fork from a prepared environment.
- **Specialized sandboxes & MCP Gateway**: Includes a stateful Code Interpreter (Python, JS/TS, and other languages), a graphical Desktop Sandbox for computer-use and browser automation, and a built-in MCP Gateway running inside the sandbox.
- **SDKs and REST API**: Provides official Python and JavaScript/TypeScript SDKs, plus an HTTP REST control plane and `envd` API usable from any other language (such as Java).
- **Deployment & billing**: Offered as a managed cloud service (per-second vCPU/RAM billing), Enterprise Bring Your Own Cloud (BYOC), or self-hosted (*E2B Embed* via Docker Compose or Terraform) on x86-64 Linux hosts with `/dev/kvm`.

## Related

- [Google Cloud Gemini Agent Environments](google-agent-environment.md)
- [exe.dev](../exe-dev.md)

## References

- [e2b.dev](https://e2b.dev)
- [github.com/e2b-dev/E2B](https://github.com/e2b-dev/E2B)
