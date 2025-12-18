# Why Does the Program Sometimes Work Without Flags?

### During early development, the program may appear to work without
### explicit flags due to:

* permissive compiler behavior

* web code paths not fully gated yet

* single-threaded execution paths

* This behavior is acceptable for a prototype and will be refined later.

# Design Principle

### Build modes reflect a core principle of NEXUS:

`Optional features should not be mandatory dependencies.`

`This keeps the system flexible and transparent.`

# Ideas, Experiments & Roadmap

This page tracks ongoing ideas and future directions for NEXUS.

Not all ideas here are guaranteed to be implemented.

---

## Terminal Improvements

Planned explorations include:
- arrow-key navigation
- raw terminal mode
- improved input handling
- more fluid CLI interaction

The goal is to move beyond menu-only interaction.

---

## Execution Engine (Planned)

Future versions aim to support:

- detecting file types:
  - .c, .cpp, .js, .sh, .java, etc.
- asking user permission before execution
- compiling when necessary
- executing files natively
- capturing stdout and stderr
- displaying output in:
  - terminal
  - web interface

Execution will always require **explicit user consent**.

---

## Web Interface Expansion

Possible future improvements:
- real-time file updates
- execution output display
- cleaner UI structure
- better separation of frontend assets

The web UI is intentionally kept simple for now.

---

## Security Considerations

Security-related ideas include:
- path sanitization
- execution restrictions
- sandboxing experiments
- permission control

Security will be addressed after core stability improves.

---

## Modularization Roadmap

Planned refactor steps:
- split `main.c` into logical modules
- define internal APIs
- reduce global state
- improve maintainability

Modularization is planned once behavior stabilizes.

---

## Long-Term Direction

NEXUS is also intended as:
- a systems programming learning platform
- an experimentation environment
- a foundation for future research-level tooling

This roadmap will evolve with the project.