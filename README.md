# Smart Memory Guard

A Windows-focused educational project combining live system RAM monitoring with an independent simulated contiguous-memory allocation lab.

## Features

- Live physical-memory metrics and process working-set monitoring using `psutil`.
- First Fit, Best Fit, and Worst Fit allocation strategies.
- Process allocation/deallocation and coalescing of adjacent free holes.
- External-fragmentation analysis, allocation-fit prediction, and compaction simulation.
- Repeatable workload comparison across the three allocation strategies.

## Technology

- Python 3.10+
- Flask
- psutil
- HTML, CSS, and JavaScript

## Run on Windows

1. Install Python and ensure it is available on PATH.
2. Double-click `RUN_WINDOWS.bat`.
3. Open http://127.0.0.1:5000 in your browser.

Or run manually:

```bash
python -m venv .venv
pip install -r requirements.txt
python app.py
```

## Important distinction

Live system metrics come from the operating system through `psutil`. The contiguous-memory allocation, fragmentation, prediction, and compaction features use a separate 1,024 MB simulation. The simulator does not manage or modify Windows physical RAM.

## Project structure

```text
app.py
requirements.txt
RUN_WINDOWS.bat
templates/index.html
static/app.js
static/style.css
CODE_AND_VIVA_GUIDE.txt
START_HERE.txt
```

See `CODE_AND_VIVA_GUIDE.txt` for the code walkthrough and viva notes.

No license is specified in this repository.