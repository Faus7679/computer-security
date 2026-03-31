# Testing

## Testing Strategy

The project uses unit tests to validate core analysis behavior and confirm that the tool handles benign and suspicious sample inputs consistently.

## Test Coverage

1. Verify entropy for empty input.
2. Verify that a trojan-like fixture is flagged by heuristic rules.
3. Verify that an adware-like fixture is classified correctly.
4. Verify that a benign file remains low risk.
5. Verify that directory-level reporting counts analyzed files.

## Test Data

The tests use harmless text-based fixtures in the `samples/` directory. These fixtures contain keywords that simulate suspicious indicators without containing executable malware.

## Expected Outcome

1. The program should complete analysis without executing any sample.
2. Suspicious fixture files should produce category matches.
3. Benign fixture files should not be falsely classified as malicious categories.
4. The generated summary should correctly count analyzed files.

## Validation Command

```powershell
pytest
```

If `pytest` is not installed yet, install the dependencies from `requirements.txt` first.
