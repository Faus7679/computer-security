# Implementation

## Development Approach

The tool was implemented using a straightforward secure programming approach:

1. define safe scope and constraints
2. build core utility functions
3. add heuristic classification rules
4. create reporting and command-line support
5. add harmless fixtures and unit tests

## Core Functions

### File Reading

The program reads file bytes with a maximum size limit. This keeps the analysis bounded and avoids executing any content.

### Hashing

MD5 and SHA-256 hashes are generated for each file. MD5 is included for compatibility with common malware intelligence workflows, while SHA-256 provides a stronger identifier.

### Entropy Calculation

Shannon entropy is computed from byte frequencies. High entropy can suggest packing, compression, or obfuscation.

### String Extraction

Printable ASCII strings of useful length are extracted from file content. These strings support simple malware family heuristics.

### Heuristic Matching

The tool uses predefined rules to associate suspicious strings with categories such as trojan, worm, virus, adware, and ransomware.

### Risk Classification

A file is labeled low, medium, or high risk using rule scores, entropy, and suspicious file extensions.

## Secure Programming Considerations

1. The tool does not run the target file.
2. The tool relies on deterministic analysis for repeatability.
3. Outputs are written as JSON for easy review and automation.
4. The implementation uses clear functions to reduce maintenance risk.

## Example Execution

```powershell
python src/malware_analysis_tool.py samples --output analysis_output/report.json
```

This command analyzes the harmless sample files and writes a JSON report.
