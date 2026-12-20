# PFN | Python Diagnostics

**Intelligent systems. Engineered for business.**

Independent PFN engineering demonstration using synthetic data only. This is not an external client project or a production system.

## Scope

Reproduce, diagnose and validate a small parsing defect with synthetic inputs.

The legacy parser raises an exception on malformed input. The proposed revision uses exact decimal arithmetic and identifies rejected row positions, rather than silently treating invalid values as zero. Tests reproduce the failure, validate recovery, reject non-finite values and handle empty input. No production code or guarantees.

## Reproduce the checks

Python 3.9+; no external dependencies. Copy the following code into `demo.py` and run `python demo.py`. The tests are built into the example.

```python
"""PFN independent demonstration: diagnose an input parsing defect."""
import unittest
from decimal import Decimal, InvalidOperation

def legacy_total(values):
    return sum(float(v) for v in values)

def validated_total(values):
    total = Decimal("0")
    rejected = []
    for index, value in enumerate(values):
        try:
            number = Decimal(str(value).strip())
            if not number.is_finite():
                raise InvalidOperation
            total += number
        except (InvalidOperation, ValueError):
            rejected.append(index)
    return total, rejected

class DiagnosticTests(unittest.TestCase):
    def test_reproduce(self):
        with self.assertRaises(ValueError):
            legacy_total(["12.50", "invalid", "3.25"])
    def test_validated(self):
        self.assertEqual(validated_total(["12.50", "invalid", "3.25"]), (Decimal("15.75"), [1]))
    def test_nonfinite(self):
        self.assertEqual(validated_total(["NaN", "Infinity", "0.10"]), (Decimal("0.10"), [0, 1]))
    def test_empty(self):
        self.assertEqual(validated_total([]), (Decimal("0"), []))

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

## Verification

4 local automated checks passed prior to publication. These are limited functional checks, not independent certification.

[PFN commercial services](https://contra.com/poet_family_networks_ll_gksyt73n/services) | [PFN GitHub profile](https://github.com/pfnsystems)
