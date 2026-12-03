---
name: write-tests
description: Plans and writes pytest tests for this package, keeping the suite small and high-signal (a test plan the user approves first, roundtrips and invariants over hard-coded values). Use whenever writing, adding, or reviewing tests, including the test for a bug fix.
---

# Writing tests

The goal is a suite that a person can read in one sitting, in which every test catches a real
failure. A few strong tests beat many weak ones: a suite too big to read is too big to maintain.

## 1. Propose a test plan, then write it

Before writing any test, list the tests you propose and wait for the user's approval. Give one
line per test: its name (the behavior), the bug it catches, and what it leaves untested. Group
the lines by public function or feature. Write only the approved tests. If you find another
test worth having while you work, propose it; never add it silently.

For a bug fix, the plan is the one test (two at most) that fails without the fix: name it in
one line and go ahead.

When you finish, list the tests you wrote, one line each, so the user can review them quickly.

## 2. Keep to a small budget

- Each test must catch a plausible bug that no other test catches, doctests included. If you
  can't name the bug, don't write the test.
- By default, write 1 to 3 tests per public function or feature. Write more only when the user
  asks or approves.
- Delete scaffolding tests (ones that drove development) once they no longer protect lasting
  behavior.

## 3. Choose what to assert

In order of preference:

1. **A roundtrip**, for a pair of inverse operations (serialize and deserialize, to and from a
   string, write and read). It doesn't pin the exact output, so the format can change without
   breaking the test. Add one pinned example only when the exact output is a contract, such as
   a file another program reads.

   ```python
   def test_molecule_survives_a_json_roundtrip() -> None:
       """A molecule read back from its JSON equals the original."""
       assert Molecule.from_json(WATER.to_json()) == WATER
   ```

2. **An invariant or relation** that must hold: a result unchanged when atoms are renumbered,
   a symmetry, a conservation law, idempotence (`canonical(canonical(x)) == canonical(x)`),
   agreement with a limiting case or with a second route to the same quantity.
3. **A known value from an independent source**: a worked example, the literature, another
   program's output, a hand calculation. Say where it comes from in the docstring.

Never write a tautological test, whose expected value is computed the same way the code
computes it. It passes by construction and can never disagree with the code:

```python
# Bad: recomputes the answer the way the code does
assert total_mass(WATER) == sum(atom.mass for atom in WATER.atoms)

# Good: an independent value (H2O, standard atomic weights)
assert total_mass(WATER) == approx(18.015, abs=0.001)
```

## 4. Test through the public interface

- Call what a user of the package calls. Don't test private (`_name`) functions: a test should
  break only when behavior changes, not when the code is refactored.
- Mock only system boundaries: external programs (quantum-chemistry codes, job schedulers), the
  network, the clock. Seed randomness instead of mocking it. Never mock this package's own
  modules.
- Check a result through the package's own interface, not a side channel. To check what a
  writer wrote, read it back with the package's reader (a roundtrip), not by parsing the file
  in the test.

## 5. What not to test

The commit hooks already run ty (types), ruff (lint and format), and import-linter (import
rules). Tests don't repeat them, so don't test:

- types, signatures, or `isinstance` (unless the type is the behavior), or that a function
  returns something
- an object built and its attributes read back
- the full text of an error message
- the behavior of Python, numpy, pydantic, pytest, or another library (test your own
  validator, not that pydantic rejects a wrong type)
- private helpers and other implementation details

## 6. Use doctests for usage

pytest runs with `--doctest-modules`, so every `Examples` block in a docstring runs as a test.
Use one to show how a function is called; use a pytest test for what the function must get
right. Don't repeat a docstring example as a test. An example shows the exact `repr` Python
prints, needs no network and no file outside the repository, and never uses
`# doctest: +SKIP`. Leave the example out when no small, self-contained call exists.

## 7. Style

- Tests go in `tests/test_<module>.py`, as plain functions, never classes.
- Each file has a module docstring saying what it tests. Each test has a docstring whose
  summary states the behavior checked.
- Name a test for the behavior: `test_smiles_roundtrip_keeps_stereo`, not `test_parse`.
- Collapse tests that differ only in inputs and expected outputs with `@mark.parametrize`.
- Shared inputs are module-level constants, built once and never mutated. Use a fixture only
  for expensive setup (`scope="module"`), teardown, `tmp_path`, or `monkeypatch`. Keep a
  fixture in the file that uses it; `conftest.py` is for one shared across files.
- Import pytest helpers by name: `from pytest import approx, mark, raises`.
- Compare floats with `approx` at its default tolerance. A looser one is a named constant with
  its unit and a comment saying why.
- Use `raises` with the most specific exception class, and `match=` only for the part of the
  message that is contract (such as the offending value), never the whole message.
- Skip visibly, never with an early `return` (pytest counts it as a pass):
  `@mark.skipif(..., reason="...")` or `importorskip("package")`.
- Mark a test that takes more than a few seconds `@mark.slow`. The pre-commit hook skips slow
  tests, and CI runs them.

## 8. Run

- `pixi run test` runs the suite, doctests included.
- `pixi run test-one test_<module>.py::test_<name>` runs one test and shows what it prints.
