# Flaky test detection - Detect and Fix Nondeterminism

A flaky test passes on some runs and fails on others with no code change in between. One flaky test poisons a whole suite. Once a team expects red runs, green runs stop meaning anything, and real regressions slide through on "just rerun it".

## Where the nondeterminism comes from

| Cause                 | Typical signature                                  |
|-----------------------|----------------------------------------------------|
| Wall-clock timing     | Asserting elapsed time stays under a threshold     |
| Unseeded randomness   | Calls into `random` without a fixed seed           |
| Test order            | One test mutates state that another test reads     |
| Shared external state | Real network, real clock, shared files             |

The first two dominate in small suites:

- A test that measures how long a function took is really testing the machine's scheduler.
- A test built on unseeded randomness is a coin flip with extra steps.

## Detection is repetition

A single run proves nothing either way. Run the suite in a loop and watch for runs that disagree:

```bash
cd /root/orders
for i in $(seq 1 10); do python3 -m unittest -q test_cache || echo "run $i failed"; done
```

How to read the result:

- **Healthy suite:** prints nothing.
- **Flaky suite:** fails some iterations and not others. The failing test name in the output points at the culprit.

This is also a job agents do well. Ask Claude Code to run the loop, read the failure, and explain which assertion is nondeterministic and why.

## Fixing means removing the nondeterminism

Widening a timing threshold from 5 ms to 500 ms only makes the coin land badly less often. The durable fix changes **what the test asserts**.

### The fix loop

1. Rerun in a loop
2. Identify the failing test
3. Find the nondeterministic input
4. Assert behavior instead
5. Prove N clean runs

### Ways to assert behavior instead

- Assert the returned value, not how long it took.
- Inject a fake clock.
- Seed the random generator.

Then prove the fix the same way you found the bug: another loop of clean runs.

## Commands this node introduces

- `python3 -m unittest -q <module>` runs one test module quietly.
- A `for` loop over `$(seq 1 10)` reruns it to expose intermittent failures.