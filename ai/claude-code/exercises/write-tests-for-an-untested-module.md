# Write tests for an untested module

```bash
Explanation

This lab tests the two demands from the topic:
Exact expected values. Compute results by hand and assert them with assertEqual. A weak check like assertGreater(x, 0) would still pass if the discount cap were raised.
Proof the suite can fail. The grader mutates a copy of pricing.py (e.g. MAX_DISCOUNT_PCT = 50 becomes 80) and reruns your tests. The cap test apply_discount(100, 80) == 50.0 fails against the mutant, so the mutant is caught.
Every expected value below is computed by hand from the source you pasted.
```

# Lab: Tests for pricecalc

## Task

`/root/projects/pricecalc/pricing.py` ships with zero tests. Use Claude Code to study it and produce `/root/projects/pricecalc/test_pricing.py`.

### Requirements

- The file uses `unittest` and defines at least three test methods.
- Every public function is exercised by name: `subtotal`, `apply_discount`, and `total_with_tax`.
- One test pins the discount cap: calling `apply_discount` with amount 100 and pct 80 must be asserted to return exactly `50.0`.
- One test covers the error path: a negative pct raises `ValueError`.
- The whole suite passes when run with the unittest runner from inside `/root/projects/pricecalc`.

The final check mutates a scratch copy of the module (it raises the discount cap) and expects your suite to fail against the mutant. Vague assertions will not survive it.

## Solution

### Suggested prompt

```bash
cd /root/projects/pricecalc
claude -p "Read pricing.py. Write test_pricing.py using unittest (no pytest). Requirements: at least three test methods; exercise subtotal, apply_discount and total_with_tax by name; assert apply_discount(100, 80) == 50.0 exactly; use assertRaises(ValueError) for a negative pct; use exact expected values, never 'greater than' checks. Then run: python3 -m unittest -q test_pricing and make sure it passes." \
  --allowedTools "Read" "Grep" "Glob" "Write" "Bash(python3 -m unittest*)"
```

### Expected `test_pricing.py`

```python
import unittest

import pricing


class TestSubtotal(unittest.TestCase):
    def test_subtotal_sums_qty_times_price(self):
        # 2*3.50 + 1*1.00 = 8.00
        self.assertEqual(pricing.subtotal([(2, 3.50), (1, 1.00)]), 8.00)

    def test_subtotal_empty_is_zero(self):
        self.assertEqual(pricing.subtotal([]), 0)


class TestApplyDiscount(unittest.TestCase):
    def test_discount_below_cap(self):
        # 200 * (1 - 0.10) = 180.0
        self.assertEqual(pricing.apply_discount(200, 10), 180.0)

    def test_discount_cap_is_50_percent(self):
        # 80% requested, capped at 50% -> 100 * 0.5 = 50.0
        self.assertEqual(pricing.apply_discount(100, 80), 50.0)

    def test_discount_exactly_at_cap(self):
        self.assertEqual(pricing.apply_discount(100, 50), 50.0)

    def test_zero_discount(self):
        self.assertEqual(pricing.apply_discount(100, 0), 100.0)

    def test_negative_pct_raises_value_error(self):
        with self.assertRaises(ValueError):
            pricing.apply_discount(100, -5)


class TestTotalWithTax(unittest.TestCase):
    def test_default_tax_rate(self):
        # 100 * 1.08 = 108.0
        self.assertEqual(pricing.total_with_tax(100), 108.0)

    def test_custom_tax_rate(self):
        # 50 * 1.10 = 55.0
        self.assertEqual(pricing.total_with_tax(50, 0.10), 55.0)


if __name__ == "__main__":
    unittest.main()
```

### Verify

Run the suite (should pass):

```bash
cd /root/projects/pricecalc
python3 -m unittest -q test_pricing; echo "exit: $?"   # expect exit: 0
```

Check requirements by grep:

```bash
grep -c 'def test_' test_pricing.py          # expect >= 3
grep -F 'subtotal' test_pricing.py
grep -F 'apply_discount' test_pricing.py
grep -F 'total_with_tax' test_pricing.py
grep -F 'apply_discount(100, 80)' test_pricing.py
grep -F 'assertRaises(ValueError)' test_pricing.py
```

Prove the suite can fail (mutation check on a scratch copy):

```bash
rm -rf /tmp/mut && mkdir /tmp/mut
cp pricing.py test_pricing.py /tmp/mut/
cd /tmp/mut
sed -i 's/MAX_DISCOUNT_PCT = 50/MAX_DISCOUNT_PCT = 80/' pricing.py
python3 -m unittest -q test_pricing; echo "exit: $?"   # expect nonzero (suite fails)
```

If the mutant exit code is nonzero, your tests have teeth.