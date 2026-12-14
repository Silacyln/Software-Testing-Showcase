# Software Verification and Validation

**Python · pytest · Pylint · Coverage analysis**

This coursework project investigates defects in a Python utility library with deliberately seeded bugs. The work combines specification-based testing with a review of the execution paths exercised by the tests.

## Designing test cases

| Technique | Example | What the test checks |
| --- | --- | --- |
| Equivalence partitioning | Membership eligibility | Representative ages from each eligibility group follow the same rule. |
| Boundary value analysis | Shipping fees | Weights just below, at and above a pricing threshold fall into the correct bands. |
| Decision tables | Leap years | Century exceptions are handled correctly, including the distinction between 1900 and 2000. |
| Control-flow analysis | Seat fees and waitlist positions | Test cases exercise different branches of the decision logic. |

## A closer look at boundary testing

A typical short string and a very long string can both pass a truncation test while an error at the exact length limit goes unnoticed. Testing one character below the limit, exactly at it and one character above it isolates the point where the behavior should change.

## Evidence and review

The project includes parameterized pytest cases, XML test results, a defect log and triage notes. Pylint findings provide a static review, while control-flow diagrams and coverage reports help identify paths that need closer inspection.

---

This repository is a public project overview. The implementation is maintained in a separate private repository.
