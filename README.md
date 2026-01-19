# Handshake

Handshake is an experiment in **automation-native software** — applications designed from the ground up to be automated, not retrofitted with APIs as an afterthought.

## Motivation

Modern automation increasingly relies on AI agents to glue together software that was never designed to cooperate. LLMs parse UIs, guess at behaviors, and work around inconsistencies.

This project explores a different approach: **designing applications that expose clear, deterministic, composable capabilities directly to coordinators** — whether those coordinators are humans, scripts, or agents.

LLMs and agents become optional frontends, not the foundation.

## What This Is

- **A minimal protocol** for application-to-application automation
- **A set of contracts** for exposing capabilities in a standard way
- **A philosophy**: capabilities should be discoverable contracts, not trial-and-error integrations
- **A testbed** using small cooperating programs to validate the protocol

## What This Is Not

- Not an AI agent framework
- Not a workflow engine  
- Not a replacement for MCP (Model Context Protocol)

## Core Principle

Software should expose what it can do **as a contract**, so any coordinator (human, script, or agent) can compose capabilities deterministically.

## MVP

**Three minimal applications demonstrating protocol-based composition:**

1. **`indexer`** — Scans directories and exposes file metadata
2. **`transformer`** — Performs operations on files (convert, rename, compress)
3. **`coordinator`** — Orchestrates indexer + transformer to demonstrate composability

**Communication:** Simple HTTP+JSON protocol  
**No LLMs, no agents, no ambiguity** — just deterministic automation through clear contracts.

## Why This Matters

If applications expose capabilities properly, automation becomes:
- **Deterministic** — same input, same output
- **Composable** — mix and match capabilities  
- **Inspectable** — understand what will happen before it happens
- **Accessible** — to humans, scripts, and agents alike

Agents are welcome to use this. But they're not required.