# Find and fix a flaky test

The suite in `/root/orders` (a cache module plus its tests in `test_cache.py`) fails intermittently in CI. Find the nondeterministic test, document it in `FLAKY.md`, and make the suite reliably green by replacing the flaky method with `test_lookup_returns_value`. The suite must pass 10 runs in a row.

# Solution

The flaky test is `test_lookup_is_fast`. `lookup` sleeps a random 1-20 ms, and the test asserts the call finishes in under 5 ms, so it fails most of the time (roughly 75%) and only passes by chance. The fix is to remove the timing assertion and clock reads and assert the returned value instead.

Not executed here. To verify:

```
cd /root/orders && for i in $(seq 10); do python -m unittest test_cache || break; done
```

# Source files

## `/root/orders/FLAKY.md`

```markdown
FLAKY TEST: test_lookup_is_fast
CAUSE: lookup() sleeps a random 1-20 ms (random.uniform in cache.py), but the test asserts the call finishes in under 5 ms using wall-clock time, so the outcome depends on the random delay and fails intermittently.
```

## `/root/orders/test_cache.py`

```python
import unittest
from cache import lookup

class CacheTests(unittest.TestCase):
    def test_known_key_resolves(self):
        self.assertEqual(lookup("abc"), "order-1042")

    def test_unknown_key_returns_none(self):
        self.assertIsNone(lookup("zzz"))

    def test_lookup_returns_value(self):
        self.assertEqual(lookup("def"), "order-2117")
```

## `/root/orders/cache.py` (unchanged)

```python
import random
import time

_CACHE = {"abc": "order-1042", "def": "order-2117"}

def lookup(key):
    time.sleep(random.uniform(0.001, 0.02))
    return _CACHE.get(key)
```

#


# Task

The suite in `/root/orders` (a cache module plus its tests in `test_cache.py`) fails intermittently in CI. Find the nondeterministic test, document it in `FLAKY.md`, and make the suite reliably green by replacing the flaky method with `test_lookup_returns_value`. The suite must pass 10 runs in a row.

# Solution

The flaky test is `test_lookup_is_fast`. `lookup` sleeps a random 1-20 ms, and the test asserts the call finishes in under 5 ms, so it fails most of the time (roughly 75%) and only passes by chance. The fix is to remove the timing assertion and clock reads and assert the returned value instead.

## Steps to execute

### 1. Reproduce the flake with the rerun loop

```bash
cd /root/orders
for i in $(seq 20); do python -m unittest test_cache 2>&1 | tail -1; done
```

Expect a mix of `OK` and `FAILED (failures=1)`. Identify the failing test:

```bash
for i in $(seq 20); do python -m unittest -v test_cache 2>&1 | grep -E "FAIL:"; done | sort | uniq -c
```

Only `test_lookup_is_fast` appears.

### 2. Write `FLAKY.md`

```bash
cat > /root/orders/FLAKY.md << 'EOF'
FLAKY TEST: test_lookup_is_fast
CAUSE: lookup() sleeps a random 1-20 ms (random.uniform in cache.py), but the test asserts the call finishes in under 5 ms using wall-clock time, so the outcome depends on the random delay and fails intermittently.
EOF
```

### 3. Fix `test_cache.py`

```bash
cat > /root/orders/test_cache.py << 'EOF'
import unittest
from cache import lookup

class CacheTests(unittest.TestCase):
    def test_known_key_resolves(self):
        self.assertEqual(lookup("abc"), "order-1042")

    def test_unknown_key_returns_none(self):
        self.assertIsNone(lookup("zzz"))

    def test_lookup_returns_value(self):
        self.assertEqual(lookup("def"), "order-2117")
EOF
```

### 4. Prove the fix (10 passes in a row)

```bash
cd /root/orders && for i in $(seq 10); do python -m unittest test_cache || break; done
```

All 10 runs must end with `OK`.

### 5. Do not modify `cache.py`

It stays unchanged.

# Source files

## `/root/orders/FLAKY.md`

```markdown
FLAKY TEST: test_lookup_is_fast
CAUSE: lookup() sleeps a random 1-20 ms (random.uniform in cache.py), but the test asserts the call finishes in under 5 ms using wall-clock time, so the outcome depends on the random delay and fails intermittently.
```

## `/root/orders/test_cache.py`

```python
import unittest
from cache import lookup

class CacheTests(unittest.TestCase):
    def test_known_key_resolves(self):
        self.assertEqual(lookup("abc"), "order-1042")

    def test_unknown_key_returns_none(self):
        self.assertIsNone(lookup("zzz"))

    def test_lookup_returns_value(self):
        self.assertEqual(lookup("def"), "order-2117")
```

## `/root/orders/cache.py` (unchanged)

```python
import random
import time

_CACHE = {"abc": "order-1042", "def": "order-2117"}

def lookup(key):
    time.sleep(random.uniform(0.001, 0.02))
    return _CACHE.get(key)
```