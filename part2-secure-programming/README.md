# Part 2: Implementing Secure Programming

This section contains a safe malware analysis tool written in Python and the SDLC documentation required for the assignment.

## Scope

The tool performs defensive analysis of suspicious files without executing them. It supports:

- file hashing
- entropy estimation
- suspicious string matching
- heuristic malware family labeling
- JSON report generation

## Layout

- `src/`: Python source code
- `docs/`: SDLC documentation
- `samples/`: harmless sample inputs for testing the analyzer
- `tests/`: unit tests
