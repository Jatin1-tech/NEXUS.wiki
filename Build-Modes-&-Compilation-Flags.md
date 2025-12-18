# Build Modes & Compilation Flags

NEXUS supports multiple build configurations.
This page explains what they do and why they exist.

---

## CLI-Only Build

```bash
gcc main.c mongoose.c -o file_manager
```
---

### This build:

* enables the terminal interface only

* does not start a web server

* does not require pthreads

* This is the simplest and most minimal configuration.

## CLI + Web Build

```bash
gcc main.c mongoose.c -o file_manager -pthread -DENABLE_WEB_SERVER
```
---

### This build:

* enables the embedded web server

* allows browser access via localhost

* may use background threads

* runs CLI and web interface together

* Purpose of -DENABLE_WEB_SERVER

* ENABLE_WEB_SERVER is a compile-time macro.

### It is used to:

* include or exclude web-related code

* keep the binary lightweight when web support is not needed

* make optional features explicit

* The web interface is intentionally not enabled by default.

## Purpose of -pthread

### The -pthread flag enables:

* thread creation

* proper linking of pthread-related symbols

* It is required only when the web server is compiled in.


## `Why Does the Program Sometimes Work Without Flags?`

### During early development, the program may appear to work without
### explicit flags due to:

* permissive compiler behavior

* web code paths not fully gated yet

* single-threaded execution paths

* This behavior is acceptable for a prototype and will be refined later.

## `Design Principle`

### Build modes reflect a core principle of NEXUS:

`Optional features should not be mandatory dependencies.`

`This keeps the system flexible and transparent.`