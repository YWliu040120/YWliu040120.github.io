---
title: "HyShell"
collection: portfolio
permalink: /portfolio/hyshell/
---

## A Safety-first Linux Terminal Agent Powered by Hy3

[Source code on GitHub](https://github.com/YWliu040120/hyshell)

HyShell is a Linux command-line agent that turns natural-language intent into controlled, explainable, previewable, confirmable, and auditable terminal operations. Rather than giving the model direct control of the computer, it separates reasoning from execution:

- **Hy3 model layer:** intent understanding, planning, tool selection, output analysis, error diagnosis, and result summarization.
- **Local execution layer:** environment discovery, secret filtering, hard safety rules, sandboxed command execution, confirmations, timeouts, and JSONL audit logs.
- **Closed-loop workflow:** plan, execute, observe, diagnose, repair, and verify, with strict step and retry limits.

The Python project uses Typer for its CLI, Rich for terminal presentation, YAML-based configuration, an OpenAI-compatible Hy3 client, `subprocess` for controlled execution, and pytest for testing. Core commands include `hy ask`, `hy run`, `hy explain`, `hy fix`, and `hy plan`.
