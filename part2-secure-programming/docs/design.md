# Design

## Overview

The malware analysis tool uses a static, rule-based design. It does not execute files. Instead, it reads file bytes, extracts useful indicators, and combines those indicators into a simple risk decision.

## Architecture

The design is organized into five logical stages:

1. Input handling: accept files or directories from the command line.
2. Data collection: read file bytes safely up to a fixed size.
3. Feature extraction: compute hashes, entropy, strings, and file format hints.
4. Heuristic classification: match indicators to malware categories and calculate risk.
5. Reporting: generate a JSON summary and optionally write it to disk.

## Main Components

### CLI Layer

The command-line interface parses user input and passes the selected files to the analysis pipeline.

### Analysis Engine

The analysis engine computes:

- file hashes for identity tracking
- entropy for rough obfuscation detection
- printable strings for human-readable indicators
- file format hints such as a probable PE signature

### Heuristic Rules

Rules map suspicious strings to malware categories such as trojan, worm, virus, adware, and ransomware. Each rule has a score and description. Matching rules contribute to an aggregate risk score.

### Report Builder

The report builder produces a consistent JSON structure containing file metadata, indicators, probable categories, and an overall risk level.

## Security Design Decisions

1. No sample execution is allowed.
2. Only static analysis is performed.
3. The read limit reduces accidental handling of excessively large files.
4. Harmless text fixtures are used for testing instead of real malware.

## Tradeoffs

1. Static analysis is safer than dynamic execution, but less accurate.
2. Heuristic scoring is transparent and easy to understand, but simpler than commercial malware engines.
3. Standard-library implementation improves portability, but excludes advanced sandboxing features.
