# Architecture Overview

This page describes how NEXUS is structured internally and how its major
components interact.

The goal is to document **how the system actually works**, not how it
*should* work in theory.

---

## Core Design Idea

NEXUS is built around a **single native core** written in C.

All interfaces — terminal and web — are layers on top of this core.
There is no separate backend for the web UI.

This ensures:
- one source of truth
- no duplicated logic
- consistent behavior across interfaces

---

## Core Responsibilities

The core currently handles:

- managing files on disk
- reading and writing file content
- maintaining a shared file list
- coordinating program flow

At the moment, most of this logic lives in `main.c`.
This is intentional for the prototype phase.

---

## CLI Interface

The CLI is the **primary and always-available interface**.

Characteristics:
- runs in the main process
- text-based UI using ANSI escape codes
- menu-driven interaction
- does not depend on the web interface

Even when the web interface is enabled, the CLI remains fully functional.

---

## Web Interface

The web interface is an **optional layer** built using the Mongoose library.

- served locally on `localhost`
- exposes file listing, viewing, and editing
- interacts with the same files as the CLI
- shares state with the core logic

The web interface exists to complement the CLI, not replace it.

---

## Threading Model (Current)

When enabled:
- CLI runs in the main thread
- web server may run in a background thread

This allows both interfaces to remain responsive.

Threading behavior is expected to evolve as the project matures.

---

## Why This Architecture?

This architecture was chosen to:

- keep the system understandable
- avoid over-abstraction
- encourage experimentation
- allow future modularization

The project prioritizes **learning and control** over early optimization.
