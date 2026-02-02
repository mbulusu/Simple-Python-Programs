# CLAUDE.md - AI Assistant Guide

This document provides guidance for AI assistants working with this repository.

## Repository Overview

**Simple-Python-Programs** is a collection of standalone Python programs demonstrating various programming concepts, algorithms, and utilities. Each program is designed to be self-contained and educational.

## Project Structure

```
Simple-Python-Programs/
├── CLAUDE.md           # This file - AI assistant guidelines
├── README.md           # Project documentation
├── requirements.txt    # Project dependencies (if needed)
├── programs/           # Main directory for Python programs
│   ├── algorithms/     # Sorting, searching, etc.
│   ├── games/          # Simple games (guessing, tic-tac-toe, etc.)
│   ├── utilities/      # Useful tools and scripts
│   ├── math/           # Mathematical computations
│   └── basics/         # Beginner-friendly examples
└── tests/              # Unit tests for programs
```

## Development Guidelines

### Code Style

- Follow **PEP 8** style guidelines
- Use meaningful variable and function names
- Add docstrings to all functions and modules
- Keep programs simple and focused on a single concept
- Include comments explaining non-obvious logic

### File Naming

- Use lowercase with underscores: `snake_case.py`
- Names should clearly describe the program's purpose
- Examples: `bubble_sort.py`, `prime_checker.py`, `tic_tac_toe.py`

### Program Structure

Each Python program should follow this template:

```python
#!/usr/bin/env python3
"""
Brief description of what this program does.

Example usage:
    python program_name.py
"""


def main():
    """Main entry point for the program."""
    # Program logic here
    pass


if __name__ == "__main__":
    main()
```

### Adding New Programs

1. Determine the appropriate category folder
2. Create the program file with a descriptive name
3. Include a module docstring explaining the purpose
4. Add a `main()` function as the entry point
5. Test the program manually before committing
6. Add unit tests in the `tests/` directory if applicable

## Common Commands

```bash
# Run a Python program
python programs/category/program_name.py

# Run tests (if pytest is installed)
pytest tests/

# Check code style (if flake8 is installed)
flake8 programs/

# Format code (if black is installed)
black programs/
```

## Git Workflow

### Branch Naming

- Feature branches: `feature/description`
- Bug fixes: `fix/description`
- Claude sessions: `claude/claude-md-*`

### Commit Messages

- Use present tense: "Add bubble sort program"
- Be descriptive but concise
- Reference related issues if applicable

### Commit Format

```
<type>: <short description>

[optional body with more details]
```

Types: `add`, `fix`, `update`, `remove`, `refactor`, `docs`, `test`

## Testing Guidelines

- Place tests in `tests/` directory
- Mirror the program structure: `tests/test_<program_name>.py`
- Use pytest for testing
- Test edge cases and typical inputs

## Dependencies

This repository aims to use Python's standard library when possible. If external dependencies are needed:

1. Add them to `requirements.txt`
2. Document why the dependency is necessary
3. Keep dependencies minimal

## AI Assistant Notes

When working on this repository:

1. **Keep it simple** - Programs should be beginner-friendly
2. **Be educational** - Include helpful comments and docstrings
3. **Stay focused** - Each program should demonstrate one concept
4. **Test thoroughly** - Verify programs work before committing
5. **Follow conventions** - Maintain consistency with existing code style

### Common Tasks

- **Adding a new program**: Create file in appropriate category, follow template
- **Fixing bugs**: Identify issue, fix, add test to prevent regression
- **Improving documentation**: Update docstrings, add examples
- **Code review**: Check for PEP 8 compliance, clarity, and correctness

## Python Version

- Target Python 3.8+ for compatibility
- Avoid deprecated features
- Use type hints where they improve clarity

## Current State

This repository is newly initialized and ready for contributions. The structure outlined above is the target organization for new programs.
