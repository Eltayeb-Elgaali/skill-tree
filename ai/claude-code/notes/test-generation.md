# Test generation

## Generating tests that can fail - Writing Tests an Agent Can't Fake

"Write tests" is easy. Tests that catch real bugs need two extra demands: **exact expected values** and **proof the suite can fail**.

### unittest (no pytest needed)
Run a test file with Python's built-in runner:

```bash
python3 -m unittest -q test_pricing
```

- Imports `test_pricing.py` from the current directory
- Runs every method named `test_*`
- Exits nonzero on failure (labs and CI key on the exit code)

Minimal example:

```python
import unittest
import example

class TestExample(unittest.TestCase):
    def test_add(self):
        self.assertEqual(example.add(2, 3), 5)
```

### What to demand from generated tests
- **Exact values you computed yourself:** assert subtotal equals `8.00`, not "greater than zero"
- **Advertised edge cases:** caps, boundaries, empty inputs
- **Error paths:** `assertRaises` for every documented exception

"Cover this module" makes agents restate the implementation. Target values force them to commit to real behavior.

### Prove the suite can fail
A suite that passes on day one proves nothing. Use a **mutation**:
1. Generate the suite and run it (all green)
2. Change the code's behavior on purpose in a scratch copy
3. Rerun the tests
4. If at least one fails, the tests have teeth; if the mutant survives, the tests are decoration

The lab automates this check.

### Commands
Nothing new beyond the `python3 -m unittest` runner, plus `assertEqual` and `assertRaises` inside a `TestCase`.