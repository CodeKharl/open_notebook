# open-notebook

A lightweight bash script for managing Jupyter Notebook sessions inside a Python virtual environment.

## Features

- Auto-detects `venv` or `.venv` directories in the current path
- Launches Jupyter Notebook and cleanly shuts it down on exit
- No manual activation of the virtual environment required

## Requirements

- Bash
- Python virtual environment (`venv` or `.venv`) with Jupyter installed

## Installation

```bash
# Clone or download the script
git clone https://github.com/CodeKharl/open-notebook.git

# Make it executable
chmod +x open-notebook.sh
```

## Usage

Move the script to the directory containing your virtual environment:

```bash
cd open-notebook.sh <venv-path>
```

Run the script:

```bash
./open-notebook.sh
```

The script will:

1. Locate the virtual environment (`venv` or `.venv`)
2. Start Jupyter Notebook using that environment
3. Shut down the notebook server when you exit

## Project Structure

```
your-project/
├── venv/           # or .venv/
└── open-notebook.sh
```
