# AUTOTRADER

Automated trading system featuring startup GitHub self-updating, a background maintenance scheduler, automated error log monitoring, and prompt-injection-hardened continuity instructions for AI assistants.

## Overview

AUTOTRADER is designed to run locally with minimal intervention. Every time the application starts, it checks the official repository for newer versions and applies updates automatically before launching the core trading routines and maintenance tasks.

## Features

* **Startup Auto-Updater:** Queries `https://github.com` upon initialization, compares local commits against the `main` branch, and pulls the latest version before executing.
* **Maintenance Scheduler:** Runs recurring background jobs to verify system health, rotate logs, and keep dependencies and processes stable.
* **Automated Error Log Monitoring:** Continuously scans local error logs to detect, flag, and summarize runtime exceptions or API timeouts.
* **LLM Continuity (`README_forLLMs.txt`):** Provides strict, injection-resistant operational guidelines so future AI models can safely maintain, debug, and extend the project if session history is erased.

## Project Structure

```text
AUTOTRADER/
├── main.py                 # Application entry point (triggers updater, scheduler, and core loop)
├── updater.py              # GitHub repository version checker and auto-pull handler
├── scheduler.py            # Background maintenance scheduler and log analyzer
├── README.md               # Project documentation
├── README_forLLMs.txt      # Hardened instructions for future LLM sessions
├── LICENSE                 # CC0-1.0 Universal License
└── logs/
    └── error.log           # System, update, and runtime error logs
