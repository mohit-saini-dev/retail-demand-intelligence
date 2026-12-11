# Development Environment Setup

## Requirements

- Python 3.10 or newer
- pip
- Git

## Clone the Repository

Clone the repository and enter its directory.

## Install Dependencies

Activate the virtual environment, then run:

    python -m pip install --upgrade pip
    python -m pip install -r requirements.txt

## Run Tests

    PYTHONPATH=src python -m pytest

## Development Notes

- Keep the virtual environment inside `.venv`.
- Do not commit virtual environment files.
- Keep raw and generated datasets out of Git.
- Run tests after making changes to reusable project code.
