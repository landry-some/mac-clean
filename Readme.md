# mac-clean

A lightweight macOS cleanup utility written in Go.

`mac-clean` scans and removes common system clutter such as caches, logs, and temporary files. It provides a simple CLI and optional TUI interface with structured logging and configurable behavior.

> ⚠️ This tool permanently deletes files. Review targets before confirming removal.

---

## Features

- Scan predefined macOS cleanup targets
- Remove selected files safely
- Optional terminal UI (TUI)
- Debug logging support
- Modular, testable architecture

---

## Installation

Build from source:

```bash
git clone https://github.com/<your-username>/mac-clean.git
cd mac-clean
go build -o mac-clean
