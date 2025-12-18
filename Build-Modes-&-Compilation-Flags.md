# Build Modes & Compilation Flags

NEXUS supports multiple build configurations.
This page explains what they do and why they exist.

---

## CLI-Only Build

```bash
gcc main.c mongoose.c -o file_manager
```

This build:

enables the terminal interface only

does not start a web server

does not require pthreads

This is the simplest and most minimal configuration.