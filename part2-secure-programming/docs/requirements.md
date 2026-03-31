# Requirements

## Purpose

Develop a safe Python malware analysis tool that examines suspicious files without executing them and produces a structured report for defensive security review.

## Problem Statement

Security teams need a lightweight method to inspect suspicious files and estimate whether they resemble malware families such as trojans, worms, viruses, adware, or ransomware. The tool must support secure, repeatable analysis suitable for classroom use.

## Functional Requirements

1. The tool shall accept one or more file or directory paths as input.
2. The tool shall analyze files using static methods only.
3. The tool shall calculate MD5 and SHA-256 hashes for each file.
4. The tool shall estimate file entropy to detect packed or obfuscated content.
5. The tool shall extract printable strings from file content.
6. The tool shall compare extracted strings against heuristic indicators for multiple malware categories.
7. The tool shall classify each file as low, medium, or high risk.
8. The tool shall generate a JSON report for terminal display and optional file export.

## Non-Functional Requirements

1. The tool must avoid executing or detonating samples.
2. The tool should be readable, modular, and easy to test.
3. The tool should use standard Python libraries where possible.
4. The tool should operate on Windows and other common desktop platforms.
5. The tool should provide consistent output formatting.

## Constraints

1. The project is educational and defensive in scope.
2. Sample files included in the project must be harmless.
3. Detection is heuristic and does not guarantee full malware identification.

## Acceptance Criteria

1. The program runs from the command line with one or more paths.
2. The analyzer identifies indicators for at least some malware categories.
3. The report includes hashes, entropy, sample strings, probable categories, and risk level.
4. Unit tests validate core behavior.
